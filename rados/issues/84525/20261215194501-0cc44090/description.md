When a replicated PG's acting set consists of the primary only (pool `size=1`, or a degraded
PG with all replicas down), deep scrub does not compare the object data against
`object_info.data_digest`.

An object whose data was altered underneath RADOS while the BlueStore checksums stayed valid
(reproduced with `ceph-objectstore-tool set-bytes`, standing in for a software or firmware
fault) shows the following:

- `deep-scrub` reports `ok`, `rados list-inconsistent-obj` is empty and no `OSD_SCRUB_ERRORS`
  are raised.
- `pg repair` reports `0 fixed`.
- The first full-object read detects the corruption (`full-object read crc 0x... != expected 0x...`).
  With no replica to recover from, the object then becomes **unfound**: the PG goes
  `recovery_unfound`, the cluster goes `HEALTH_ERR` (`OBJECT_UNFOUND`, `PG_DAMAGED`, `SLOW_OPS`)
  and client reads block indefinitely.

The read path therefore detects the corruption reliably, but the background check meant to find
it before a client does (deep scrub) does not. The cluster reports a clean scrub on corrupted data.

The comparison against `object_info` does not need a second copy: the digest is stored in the
object_info and the primary computes the data digest during deep scrub anyway. With replicas,
the same check reports `data_digest_mismatch_info` as expected (see the related issues).

h3. Environment

```
ceph version 18.2.8 (efac5a54607c13fa50d4822e50242b86e6e446df) reef (stable)
```
- Deployment: cephadm, 1 host, 1 OSD (BlueStore, `bluestore_csum_type = crc32c`)
- `osd_skip_data_digest = false` (default)
- Defaults otherwise

## Steps to reproduce

Run on a **test cluster only**. The steps stop an OSD and corrupt one object.

Terminal 1 is an admin shell (`cephadm shell`) 
Terminal 2 is a root shell on the OSD host. Replace `osd.0` / `ceph-0` with your OSD id.

**1. Create a size=1 pool and write one object (Terminal 1)**

```bash
ceph osd pool create scrubrepro 1 1
ceph config set mon mon_allow_pool_size_one true
ceph osd pool set scrubrepro size 1 --yes-i-really-mean-it
ceph config set mon mon_allow_pool_size_one false
ceph osd pool application enable scrubrepro rados
dd if=/dev/urandom of=/tmp/obj bs=1M count=1
rados -p scrubrepro put testobj /tmp/obj
ceph osd map scrubrepro testobj          # note the PG id
PG=<pgid>
```

**2. Flip one byte while the OSD is stopped (Terminal 2)**

```bash
FSID=$(ls /var/lib/ceph | grep -E '^[0-9a-f-]{36}$')
cephadm shell -- ceph osd set noout
systemctl stop ceph-$FSID@osd.0.service
cephadm shell --name osd.0
```

Inside the OSD container:

```bash
PG=<pgid>
T="ceph-objectstore-tool --data-path /var/lib/ceph/osd/ceph-0 --pgid $PG testobj"
$T dump | grep -iE 'digest|flags'     # object_info has data_digest set (flag "data_digest")
$T get-bytes /tmp/before
python3 -c "d=bytearray(open('/tmp/before','rb').read()); d[524288]^=0xFF; open('/tmp/after','wb').write(d)"
$T set-bytes /tmp/after
$T get-bytes /tmp/check && sha256sum /tmp/before /tmp/check   # hashes differ
exit
```

Back on the host:

```bash
systemctl start ceph-$FSID@osd.0.service
cephadm shell -- ceph osd unset noout
```

**3. Deep scrub (Terminal 1)**

```bash
ceph pg ls | grep "^$PG "                         # wait for active+clean
ceph pg $PG query | grep last_deep_scrub_stamp
ceph config set osd.0 debug_osd 10
ceph pg deep-scrub $PG
# wait until last_deep_scrub_stamp changes
rados list-inconsistent-obj $PG --format=json-pretty
ceph health detail
ceph config rm osd.0 debug_osd
```

**4. Repair (Terminal 1)**

```bash
ceph pg repair $PG
# wait until last_deep_scrub_stamp changes again
rados list-inconsistent-obj $PG --format=json-pretty
```

**5. Read (Terminal 1)**

```bash
timeout 60 rados -p scrubrepro get testobj /tmp/out; echo "exit=$?"
ceph health detail
ceph pg $PG list_unfound
```

**Cleanup**

```bash
ceph pg $PG mark_unfound_lost delete
ceph config set mon mon_allow_pool_delete true
ceph osd pool delete scrubrepro scrubrepro --yes-i-really-really-mean-it
ceph config set mon mon_allow_pool_delete false
```

h3. Expected result

At step 3, deep scrub reports `data_digest_mismatch_info` for `testobj`.
The PG becomes `inconsistent`, `OSD_SCRUB_ERRORS` / `PG_DAMAGED` are raised and `list-inconsistent-obj` lists the object.
Repair cannot fix it, because there is no other copy, but the operator learns about the
corruption before a client reads the object.

h3. Actual result

Pool and PG mapping:
```
osdmap e402 pool 'scrubrepro' (11) object 'testobj' -> pg 11.780569b (11.1b) -> up ([0], p0) acting ([0], p0)

```

`ceph-objectstore-tool ... testobj dump` (step 2), showing that the digest is present in object_info:
```
"flags": [ "data_digest" ],
"data_digest": "0x8557e162",
"omap_digest": "0xffffffff",
```

Deep scrub (step 3), OSD log:
```
log_channel(cluster) log [DBG] : 11.1b deep-scrub starts
log_channel(cluster) log [DBG] : 11.1b deep-scrub ok
```
`rados list-inconsistent-obj 11.1b`:
```
{
    "epoch": 406,
    "inconsistents": []
}
```
`ceph health detail` shows no scrub errors (only `POOL_NO_REDUNDANCY` and `TOO_MANY_PGS`, the latter
caused by the autoscaled test pool).

Repair (step 4), OSD log:
```
log_channel(cluster) log [DBG] : 11.1b repair starts
log_channel(cluster) log [DBG] : 11.1b repair ok, 0 fixed
```

Read (step 5): `rados get` blocks; `timeout` ends it with `exit=124`. OSD log:
```
log_channel(cluster) log [ERR] : 11.1b full-object read crc 0x99c08341 != expected 0x8557e162 on 11:d96a01e0:::testobj:head
osd.0 pg_epoch: 408 pg[11.1b( ... active+clean m=1 u=1] rep_repair_primary_object No other replicas available for 11:d96a01e0:::testobj:head
```
The `expected` value is the `data_digest` from object_info shown above, i.e. the digest deep scrub
could have checked.

`ceph health detail` after the read (pool list shortened):
```
HEALTH_ERR 1/6396 objects unfound (0.016%); Possible data damage: 1 pg recovery_unfound; Degraded data redundancy: 1/6396 objects degraded (0.016%), 1 pg degraded; 10 pool(s) have no replicas configured; 1 slow ops, oldest one blocked for 185 sec, osd.0 has slow ops; too many PGs per OSD (385 > max 250)
[WRN] OBJECT_UNFOUND: 1/6396 objects unfound (0.016%)
    pg 11.1b has 1 unfound objects
[ERR] PG_DAMAGED: Possible data damage: 1 pg recovery_unfound
    pg 11.1b is active+recovery_unfound+degraded, acting [0], 1 unfound
[WRN] PG_DEGRADED: Degraded data redundancy: 1/6396 objects degraded (0.016%), 1 pg degraded
    pg 11.1b is active+recovery_unfound+degraded, acting [0], 1 unfound
[WRN] SLOW_OPS: 1 slow ops, oldest one blocked for 185 sec, osd.0 has slow ops
```

The same behaviour was observed in 7 earlier runs on the same version, where the object was an
RGW data object (1 MB, versioned bucket) read through S3; RGW requests then hung until the client
timed out.

h3. AI Analysis

`src/osd/scrubber/scrub_backend.cc` (reef):

```cpp
void ScrubBackend::update_authoritative()
{
  dout(10) << __func__ << dendl;

  if (m_acting_but_me.empty()) {
    return;
  }

  compare_smaps();  // note: might cluster-log errors
```

`m_acting_but_me` is the acting set minus the primary. It is built in the primary's
`ScrubBackend` constructor from `m_pg->get_actingset()` (`PgScrubber::on_init()`). With a
primary-only acting set it is empty, so this whole chain is skipped:

`compare_smaps()` → `compare_obj_in_maps()` → `select_auth_object()` / `match_in_shards()` →
`compare_obj_details()`

`compare_obj_details()` holds the only object_info digest check:

```cpp
if (auth_oi.is_data_digest() && candidate.digest_present &&
    auth_oi.data_digest != candidate.digest) {
  ...
  shard_result.set_data_digest_mismatch_info();
}
```

`scrub_snapshot_metadata()` still runs, but it checks only object_info presence and size, not
the digest.

The gate depends on the acting set, not on the pool size. A `size=3` PG that is temporarily
down to its primary would skip the check as well, so this is not limited to `size=1` setups.

Possible fix: when `m_acting_but_me` is empty, still compare each object's computed digest in the
primary's scrub map against `object_info.data_digest` (and `omap_digest`), and report
`data_digest_mismatch_info` / `omap_digest_mismatch_info`.

h3. Related issues

- #24875: the read path tries to recover from replicas instead of returning EIO on a checksum
  error. With no replica the object becomes unfound and client ops block, which is the
  behaviour seen in step 5. That consequence is accepted here; the issue is that scrub does
  not report the corruption before a read does.
- #21388 / #25085: with 3 replicas, deep scrub does report `data_digest != data_digest from auth oi`.
  The check exists and works when replicas are present.
- #10534: deep scrub detects a single bad replica against the digest (multi-replica).
- #53240: another cause of `full-object read crc` mismatch that leads to unfound (truncate bug,
  fixed). Not the same cause.

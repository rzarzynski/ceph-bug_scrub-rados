We found that LRC pools written by the pre-Tentacle codec can fail degraded reads with EIO once their OSDs run Tentacle code. Reads with all shards present work. Losing two shards in one local group is enough.

This affects every k/m/l profile with m >= 2, and explicit layer lists where a layer with two or more coding chunks names no plugin. Pools created on Tentacle or later are consistent. @PendingReleaseNotes@ says upgraded pools "will continue to use their existing plugin". These do not.

We had no Squid packages, so we emulated the upgrade on a build from main (986f3c892e7), whose LRC layer setup matches tentacle. We did not test recovery, range reads, or objects without a data digest (the digest check is what turns the bad decode into EIO).

h3. Steps to reproduce

Codec only. The v0.92 corpus was encoded before Tentacle, and its LRC entries fail on main:

<pre>
$ git submodule update --init ceph-erasure-code-corpus      # in the source root
$ cd build
$ bin/ceph_erasure_code_non_regression --check --erasure-code-dir lib \
      --base ../ceph-erasure-code-corpus/v0.92-988 \
      --plugin lrc --stripe-width 4096 \
      --parameter k=2 --parameter m=2 --parameter l=2
chunk 4 encodes differently
</pre>

All 18 LRC entries fail on the second global parity (chunk 6 for k=4 m=2 l=3 and k=8 m=4 l=3). With explicit layers, the entry passes if the global layer names jerasure and fails if it names isa. The attached program erases chunks 0 and 1 of v0.92 data: @decode()@ returns 0 but both chunks are wrong.

Cluster. Create a pool encoded as Squid would, with the global layer forced to jerasure:

<pre>
$ cd build
$ MON=1 MGR=1 MDS=0 OSD=6 ../src/vstart.sh -n -l --without-dashboard --osds-per-host 1
$ bin/ceph osd set noscrub; bin/ceph osd set nodeep-scrub
$ bin/ceph osd erasure-code-profile set lrcold plugin=lrc mapping=D__D__ \
      layers='[["Dc_Dc_","plugin=jerasure"],["DDc___",""],["___DDc",""]]' \
      crush-failure-domain=osd
$ bin/ceph osd pool create lrcpool 8 8 erasure lrcold --autoscale-mode=off
$ for i in $(seq 1 32); do
      head -c 65536 /dev/urandom > obj$i
      bin/rados -p lrcpool put obj$i obj$i
  done
</pre>

Wait for active+clean. Switch the profile to the k/m/l form a Squid pool has stored all along, and restart the OSDs:

<pre>
$ bin/ceph osd erasure-code-profile set lrcold plugin=lrc k=2 m=2 l=2 \
      crush-failure-domain=osd --force --yes-i-really-mean-it
$ ../src/stop.sh osd; for i in 0 1 2 3 4 5; do bin/ceph-osd -i $i -c ceph.conf; done
</pre>

Once active+clean, all objects still read correctly with every shard present. Stop the OSDs at acting positions 0 and 1 of obj2's PG (here PG 2.0, acting [3,0,5,4,2,1]) and read it:

<pre>
$ bin/ceph osd map lrcpool obj2
$ bin/ceph osd set noout; bin/ceph osd set norecover; bin/ceph osd set nobackfill; bin/ceph osd set norebalance
$ pkill -f 'ceph-osd -i 3 '; pkill -f 'ceph-osd -i 0 '; bin/ceph osd down 3 0
$ bin/rados -p lrcpool get obj2 out2
error getting lrcpool/obj2: (5) Input/output error
</pre>

The primary (osd.5 here) logs:

<pre>
log [ERR] :  full-object read crc 0x7e58abec != expected 0x187ac615 on 2:104778fc:::obj2:head
</pre>

The same read before the switch returns correct data. Reads in PGs that go down block; skip those objects.

If obj2 still reads correctly, its PG kept the old codec: an OSD builds a PG's codec from the osdmap epoch stored with the PG, which can predate the switch. Restarting the OSDs again after active+clean should fix that (not tested). A real upgrade has no such split.

h3. Root cause

Commit 25cac0fea2d (https://github.com/ceph/ceph/pull/58052), first released in v20.1.0, changed the default plugin for LRC layers in @ErasureCodeLrc::layers_init()@ from jerasure to isa.

The stored profile never records the layer plugin. @parse_kml()@ generates k/m/l layers with an empty configuration, and @init()@ removes the generated layers from the profile. Each OSD fills in its own build's default.

jerasure and isa @reed_sol_van@ share the first coding row (XOR) but not the later ones. Any decode that needs a layer's second coding chunk is wrong.

QA misses this because the corpus workunit (@qa/workunits/erasure-code/encode-decode-non-regression.sh@) ignores or never reaches the LRC results.

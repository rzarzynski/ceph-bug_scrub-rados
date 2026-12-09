From conversation in slack reported by Bill Scales:

Test creates 3 pools - a replica 3, a 2+1 old EC and a 2+1 fast EC pool.
We restrict the pools to 1 PG and set upmap so we know which OSD's are going to be used

<pre>
# Step 0 - Setup
MDS=0 MON=1 OSD=6 MGR=1 ../src/vstart.sh --new -e -x --localhost -o "debug osd = 20"
dd if=/dev/random of=64kfile bs=65536 count=1
dd if=/dev/random of=4kfile bs=4096 count=1
ceph osd pool set noautoscale
ceph balancer off
ceph osd pool create replica --pg_num=1 --pool_type=replicated --size=3
ceph osd pool create ec_old --pg_num=1 --pool_type=erasure
ceph osd pool create ec_fast --pg_num=1 --pool_type=erasure
ceph osd pool set ec_old allow_ec_overwrites true
ceph osd pool set ec_fast allow_ec_overwrites true
ceph osd pool set ec_fast allow_ec_optimizations true
ceph osd pg-upmap 3.0 0 1 2
ceph osd pg-upmap 4.0 0 1 2
ceph osd pg-upmap 5.0 0 1 2
ceph df
</pre>

Output
<pre>
--- POOLS ---
POOL     ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr      1    1  449 KiB        2  1.3 MiB      0    198 GiB
ec        2    1      0 B        0      0 B      0    297 GiB
replica   3    1      0 B        0      0 B      0    198 GiB
ec_old    4    1      0 B        0      0 B      0    396 GiB
ec_fast   5    1      0 B        0      0 B      0    396 GiB
</pre>

Next step:

<pre>
# Step 1 - write one 64K object to each pool, pools have 64K stored, used is 3x for replica and 1.5x for ec as expected
rados put --pool replica test1 64kfile
rados put --pool ec_old test2 64kfile
rados put --pool ec_fast test3 64kfile
rados stat --pool replica test1
rados stat --pool ec_old test2
rados stat --pool ec_fast test3
sleep 10
ceph df
</pre>

Output

<pre>
replica/test1 mtime 2025-08-27T08:39:18.000000+0100, size 65536
ec_old/test2 mtime 2025-08-27T08:39:18.000000+0100, size 65536
ec_fast/test3 mtime 2025-08-27T08:39:18.000000+0100, size 65536

--- POOLS ---
POOL     ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr      1    1  449 KiB        2  1.3 MiB      0    198 GiB
ec        2    1      0 B        0      0 B      0    297 GiB
replica   3    1   64 KiB        1  192 KiB      0    198 GiB
ec_old    4    1   64 KiB        1   96 KiB      0    396 GiB
ec_fast   5    1   64 KiB        1   96 KiB      0    396 GiB
</pre>

Everything as expected

Next step:

<pre>
# Step 2 - choose different OSDs for the PGs to force recovery of all shards - emulating a rebalance, capacities shouldn't change
ceph osd pg-upmap 3.0 3 4 5
ceph osd pg-upmap 4.0 3 4 5
ceph osd pg-upmap 5.0 3 4 5
sleep 15
ceph df
</pre>

Output

<pre>
--- POOLS ---
POOL     ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr      1    1  449 KiB        2  1.3 MiB      0    198 GiB
ec        2    1      0 B        0      0 B      0    297 GiB
replica   3    1  128 KiB        1  384 KiB      0    198 GiB
ec_old    4    1  128 KiB        1  192 KiB      0    396 GiB
ec_fast   5    1  128 KiB        1  192 KiB      0    396 GiB
</pre>

QUESTION: Why has stored capacity and used capacity doubled? The logs show the objects and PGs being deleted from OSDs 0, 1 and 2. Even if there is some residue of the objects on OSDs 0,1 and 2 that doesn't justify doubling the stored capacity?

As a separate test I tried moving the pg upmap back to 0 1 2, this didn't increase any of the capacities further.

Next Step:
<pre>

# Step 3 - take a snapshot, no change in usage 
ceph osd pool mksnap replica snap1a
ceph osd pool mksnap replica snap1b
ceph osd pool mksnap ec_old snap2a
ceph osd pool mksnap ec_old snap2b
ceph osd pool mksnap ec_fast snap3a
ceph osd pool mksnap ec_fast snap3b
sleep 10
ceph df
</pre>

Output

<pre>
--- POOLS ---
POOL     ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr      1    1  449 KiB        2  1.3 MiB      0    198 GiB
ec        2    1      0 B        0      0 B      0    297 GiB
replica   3    1  128 KiB        1  384 KiB      0    198 GiB
ec_old    4    1  128 KiB        1  192 KiB      0    396 GiB
ec_fast   5    1  128 KiB        1  192 KiB      0    396 GiB
</pre>

As expected no capacities change

Next step:

<pre>
# Step 4 - append the objects with 4K of data, capacities will increase
rados append --pool replica test1 4kfile
rados append --pool ec_old test2 4kfile
rados append --pool ec_fast test3 4kfile
rados stat --pool replica test1
rados stat --pool ec_old test2
rados stat --pool ec_fast test3
sleep 10
ceph df
</pre>

Output

replica/test1 mtime 2025-08-27T08:43:02.000000+0100, size 69632
ec_old/test2 mtime 2025-08-27T08:43:02.000000+0100, size 69632
ec_fast/test3 mtime 2025-08-27T08:43:02.000000+0100, size 69632

<pre>
--- POOLS ---
POOL     ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr      1    1  449 KiB        2  1.3 MiB      0    198 GiB
ec        2    1      0 B        0      0 B      0    297 GiB
replica   3    1  196 KiB        2  396 KiB      0    198 GiB
ec_old    4    1  200 KiB        2  204 KiB      0    396 GiB
ec_fast   5    1  197 KiB        2  200 KiB      0    396 GiB
</pre>

QUESTION: Why 197KB for ec_fast? We expect fast EC to not pad the objects, so appending 4K should have increased stored capacity by 4K and used capacity by 8K (4K data + 4K parity). In contrast old EC pads the object so stored capacity increases by 8K (4K data + 4K padding) and used capacity by 12K (4K data + 4K padding + 4K parity).This is running a recent version of main so is missing fix pack 2 and fix pack 3 changes to fast EC - possibly the 5K increase is a bug that has been fixed, need to retest with all the EC fixes.

<pre>
SplitOp sends an op as a single EC direct read when all its reads fall in one chunk. If the op also holds
ops only the primary may run (CALL, STAT, GETXATTR(S), CMPXATTR, CHECKSUM, or a version request), it takes
this shortcut only when the reads are in raw shard 0's chunk, and SplitOp::prepare_single_op() sends the
whole op to the OSD of shard 0. It does not check that this OSD is the primary.

Shard 0 can be up and in the acting set without being the primary:
- Primary affinity: OSDMap makes the first shard whose OSD passes the affinity check the primary. If the
  OSDs of all k data shards are rejected, a parity shard becomes primary. Optimized EC only overrides the
  choice (with a pg_temp) when it lands on data shard 1..k-1, so a parity primary stays.
- ceph osd primary-temp.

The OSD runs an EC direct read on any shard in the acting set, so the CALL runs on a shard that is not the
primary. Shard 0 has the object's xattrs, omap and version, but a cls method's cls_cxx_read() sees only
shard 0's data, and a CHECKSUM starts an EC read on a non-primary (not tested).

Example, k=2 m=1 on three OSDs with primary affinity 0 on osd.0 and osd.1: a PG with acting [1,0,2] has
osd.2 (the parity shard) as primary. An op of READ 0~2K and CALL lock.get_info is sent to osd.1.

Introduced by d628f853834 (https://github.com/ceph/ceph/pull/66459, merged 2026-06-03), which is also in
the umbrella branch. https://github.com/ceph/ceph/pull/72016 (80836) changes the same validation but keeps
the rule.

Proposed fix: send such an op direct only when the read's shard is the primary's shard, and otherwise
leave it to go to the primary.
</pre>

<pre>
On a pool with EC optimizations, an op that the client's SplitOp sends as an EC direct read carries
CEPH_OSD_FLAG_EC_DIRECT_READ, and the OSD marks the whole OpRequest ec_direct_read(). If the op also holds a
CALL, the class method's own reads run in that op context: cls_cxx_read2() issues CEPH_OSD_OP_SYNC_READ through
do_osd_ops(), and do_read() tests ec_direct_read() before ec_sync_read(), so the read goes to
ECBackend::objects_read_local(). That returns only this shard's data within the range, as packed in the shard
object (ro_range_to_shard_range()), and nothing on a parity shard. The method gets wrong or short data with no
error: check_direct_read() only checks the op's top-level READ and SPARSE_READ.

A CALL reaches a direct read in two ways, and neither needs a pool over zones:
- Single op: when every read in the op falls in raw shard 0's chunk, SplitOp::prepare_single_op() sends the
  whole op, CALL included, to raw shard 0 with CEPH_OSD_FLAG_EC_DIRECT_READ, also when raw shard 0 is the
  primary. With OPERATION_LOCALIZE_READS on a pool over zones it is the client's zone's raw shard 0.
- Split op: SplitOp passes the CALL through on the reference sub-read to the primary, and that sub-read also
  carries CEPH_OSD_FLAG_EC_DIRECT_READ. do_op() marks a direct read ec_direct_read() on the primary as on any
  other shard, so the method runs in direct-read mode on the primary too.

Example, k=2 m=1, 4K chunks, a 16K object (chunks c0 c1 c2 c3; raw shard 0 holds c0 and c2):
- cls_cxx_read(0, 16K) on raw shard 0 returns 8K, c0 then c2.
- cls_cxx_read(4K, 4K) on raw shard 0 returns nothing.
- Any cls_cxx_read() on a parity-shard primary returns nothing.
A read within the first chunk on raw shard 0 is right, as there shard and object offsets are the same.
Xattr, omap and stat reads in a class method are right on raw shard 0 and on the primary, as primary-capable
shards are updated by every write.

No current user is known to hit this. It needs one read op with a CALL whose method reads object data beyond
the first chunk and a READ or SPARSE_READ of non-zero length, on a FastEC pool, from a client with
BALANCE_READS (per op, or rados_replica_read_policy = balance for every read), or LOCALIZE_READS on a pool
over zones. rados_replica_read_policy_on_objclass (default false) does not stop it: it clears those flags only
for IoCtx::exec() and aio_exec(), which send a CALL alone. Erasure coded pools without EC optimizations
refuse cls_cxx_read() with -EOPNOTSUPP, so no class method that reads object data ran on erasure coded pools
before FastEC. RGW and librbd send their class methods that read object data (cls_fifo, cls_queue,
cls_2pc_queue, cls_rgw_gc, the cls_rbd object map) as CALL-only ops, which SplitOp never splits or sends
direct. But FastEC pools support omap, so RGW and RBD metadata pools can now be erasure coded. With a balanced
read policy, or a localized one on a pool over zones, a change that adds a read to such an op, or a new class
method, would get wrong data silently.

Possible fixes, not tried:
- OSD: in a direct read, fail a nested SYNC_READ (and CHECKSUM) that needs data from other shards with -EAGAIN,
  so that the client sends the op again to the primary without the direct-read flags. On the primary, it could
  instead run as an EC read.
- Client: never send a CALL in a direct read. Every such op then goes to the primary, across the inter-zone
  link for a pool over zones when the primary is in the other zone.

#81773 is about a single op whose reads are in raw shard 0's chunk going to raw shard 0 when that is not the
primary. Its proposed fix (send such an op direct only to the primary's shard) would fix this bug only there:
when raw shard 0 is the primary, the op still goes to it as a direct read. It would also send every chunk 0 read
that asks for the object version from a client outside the primary's zone to the primary, across the inter-zone
link, where today it is read from the client's zone. #82981 is about the version sub-read of a split read.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

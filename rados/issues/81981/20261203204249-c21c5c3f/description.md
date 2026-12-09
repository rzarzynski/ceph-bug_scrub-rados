<pre>
Three problems in pool migration (https://github.com/ceph/ceph/pull/69112) with reads that do not go to
the primary: EC split (direct) reads are set up wrongly, and replica and shard reads can return stale data.

1. Split reads are planned on the wrong pool.

Pool migration sends an op to a different pool from the one it is addressed to:
- An op on the target pool goes back to the source pool for PGs that have not migrated yet. The target
  takes the pool's name, so this is every client that opens the pool by name.
- An op on the source pool's id goes forward to the target for PGs that have migrated, and for every PG
  once the migration has finished. The source stays as a stub for as long as the target exists, so this
  lasts for any client that addresses the pool by id, such as an IoCtx opened before the migration.

SplitOp::create() decides whether to split or direct-read, and plans the shards, from the pool in
base_oloc. _calc_target() then routes the op to the other pool. When the two pools have different
layouts, the sub-reads pair shard indexes planned for one pool with the acting set of the other.

Reproduced on a cluster (1 mon, 7 OSDs) with #69112 at d37c393093b. The source was an EC k=2 m=1 pool with
split reads, migrated to EC k=4 m=2, and the client used rados_replica_read_policy=balance:
- Wrong data, no error. A 4K read at offset 8192, by pool name, of an object whose PG had not migrated
  returned the source's parity for that stripe (1630 of 1630 such reads). After the migration had
  finished, the same read by the source pool's id returned the data at offset 16384.
- Client abort. By pool name, reads that need data chunk 3 index acting[3] of the 3-OSD source acting set
  (a std::vector assertion in a Debug build, an out-of-bounds read otherwise).
- Client abort. A direct read of an object that has already been copied, in a PG that is still
  migrating, gets a pool migration redirect from the source shard. _op_submit() does not recalculate the
  target of EC_DIRECT_READ ops, so the retry goes to the same shard and gets the same watermark, and
  Objecter::handle_osd_op_reply() fails ceph_assert(found).

Reads with the default read policy were correct throughout.

2. --enable_ec_optimizations is applied too late.

prepare_new_pool() applies --enable_ec_optimizations after it has chosen the stripe unit and decided
whether the pool allows split reads, which both depend on EC optimizations being enabled. A pool created
or migrated with the option is an optimized EC pool, but it gets the 4K default stripe unit of an
unoptimized pool instead of 16K, and no split_reads flag, so clients never read its shards directly.
osd_pool_default_flag_ec_optimizations does not have this problem.

Until (2) is fixed, (1) only affects pools whose split reads were enabled some other way: with
"ceph osd pool set <pool> allow_ec_optimizations true", with osd_pool_default_flag_ec_optimizations, or by
an upgrade. Fixing (2) alone would make (1) the normal case for migrations that use the option.

3. Replica and shard reads can return data older than an acknowledged write.

An OSD of a source PG treats an object as migrated as soon as it applies the object's delete: the primary
when it submits the delete, a replica or shard when the delete's sub-write reaches it. The primary starts
redirecting clients to the target at once. A client can then write the object in the target, while a
replica whose delete is still in transit serves the old copy to balanced and localized reads, and to EC
split reads that do not ask for the object's version. can_serve_read() does not catch it: the replica's
log has no entry for the delete yet.

Reproduced on a cluster with #69112 at d37c393093b, built together with
https://github.com/ceph/ceph/pull/72643, which does not change this code. The OSDs' messages to one OSD of
the source were delayed with ms_inject_delay_* (up to 8 s), reads were sent to that OSD, and a client wrote
each object as soon as the primary logged its delete.
- Replicated size 2 source, localized reads: 15 of 16 objects returned the old data for up to 7.2 s
  after the write was acknowledged.
- The same with balanced reads: 6 of 16 objects, for up to 60 ms.
- EC k=2 m=1 source, split reads that do not ask for the version: 11 of 11 objects, for up to 6.3 s.
  Split reads that ask for the version are safe: the primary's version read catches it.

Fix:
1. SplitOp plans a read of a migrating pool for the pool that _calc_target() routes it to, and takes
   that pool's layout from target_oloc. A direct read that a migration redirects takes the -EAGAIN path,
   so that it is redriven to the primary instead of resent to the same shard.
2. prepare_new_pool() applies --enable_ec_optimizations before those decisions, as it applies
   osd_pool_default_flag_ec_optimizations.
3. The primary redirects with a committed watermark, which passes an object only once its delete has
   committed on every shard. An op on an object whose delete has not committed waits for the commit. A
   replica or shard bounces a read of a migrated object to the primary with -EAGAIN.
</pre>

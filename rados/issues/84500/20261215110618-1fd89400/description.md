<pre>
PrimaryLogPG::on_shutdown() (src/osd/PrimaryLogPG.cc:13880) clears the pool migration state
(cancel_pool_migration_copy_ops(), PrimaryLogPG.cc:11319: pool_migration_copy_tids,
pool_migrations_in_flight, pool_migration_head_copy_in_flight,
pool_migration_clones_in_flight), cancels the copy ops with op_cancel(tids, -ECANCELED), and
zeroes recovery_ops_active (cancel_recovery()). It does not change last_peering_reset or
pool_migration_quiesce_reason.

C_Migrate::finish() (PrimaryLogPG.cc:15956) checks the in-flight set only when
r == -ECANCELED:

    if (r == -ECANCELED) {
      if (!pg->pool_migrations_in_flight.count(oid)) {
        // Objecter/OSD shutdown path
        return;
      }

A copy whose reply the Objecter handled just before op_cancel() is not cancelled: its
C_Migrate is already queued on the Objecter finisher (C_OnFinisher) with r=0, waiting for the
PG lock. When on_shutdown() releases the lock, it runs with stale == false (the interval has
not changed) and no quiesce reason, so it carries on as if the PG were still migrating:

* COPY_HEAD: finish_recovery_op() hits ceph_assert(recovery_ops_active > 0)
  (src/osd/PG.cc:506).
* COPY_DELETE_NEXT for an object that is not the watermark:
  pool_migration_source_start_delete() hits
  ceph_assert(pool_migrations_in_flight.contains(pool_migration_watermark))
  (PrimaryLogPG.cc:16115).
* COPY_DELETE_NEXT for the watermark object: it submits a source delete on the shut-down PG,
  and for a clone then hits ceph_assert(pg->pool_migration_clones_in_flight.count(head))
  (PrimaryLogPG.cc:16015).

This needs a slow shutdown (osd_fast_shutdown=false, as vstart clusters and the
rados/verify valgrind jobs use). With the default fast shutdown the OSD exits before
on_shutdown() runs. It would show as an OSD abort at stop in a run that migrates a pool.

Found by reading the code while reviewing PR 74799 (osd: wait for the last commits of the PGs
before the op threads stop), whose new wait does not cover a transaction queued this way; not
reproduced. Line numbers are at main 27dbfbb50df. PR 74952 (pool migration fix pack 2, head
f8d9389bf2d) reworks the r=0 COPY_DELETE_NEXT path (batch clone deletion) but still checks the
in-flight set only for -ECANCELED.

Possible fix: in C_Migrate::finish(), return for any r once the PG has shut down
(pg->is_deleting(), set by PeeringState::shutdown()), or when oid is no longer in
pool_migrations_in_flight.
</pre>

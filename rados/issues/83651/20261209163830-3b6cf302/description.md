<pre>
At the start of each interval, a migration source PG blocks writes to the object at its
migration watermark (is_degraded_or_backfilling_object(), src/osd/PrimaryLogPG.cc:702):

  if (pool_migration_watermark == soid && new_pool_migration_interval)
    return true;

new_pool_migration_interval is only cleared in recover_pool_migration() when a copy starts
(PrimaryLogPG.cc:16995), which needs a granted target reservation. When the source cannot
get one (the target is too full, the migration is suspended, or the reservation keeps
failing), the flag stays set and a client write to the watermark object waits in
waiting_for_degraded_object until the migration resumes and that object has migrated.
d9c9ddefcc5 ("don't block or strand client writes while pool migration is stalled") stopped
this for the in-progress range, but not for this start-of-interval case.

Build 1cd35513b0a = main 40e758bb5bf + pool migration fix pack 1 (line numbers are at that build).

Seen in
https://pulpito.ceph.com/jamiepryde-2026-11-26_23:00:57-rados-wip-jamiepryde-pool-migration-fix-pack-1-261126-distro-default-trial/798881/
rados/thrash-erasure-code, isa k=6 m=3, thrashers/minsize_recovery, workloads/rados-default,
with pool migration enabled in every job:

* 03:48:37 ceph_test_rados starts migrating the pool.
* 03:48:40 op 74, client.4823.0:270 "rollback 2" on trial11917929-36, is sent. The object is
  the lowest in source PG 1.f, so it is the PG's watermark.
* PG 1.f changes interval 87 times in the next 44 minutes, and restarts at that watermark
  each time:
    _on_activate_committed pool_migration_info.begin=1:f1c96fa4:::trial11917929-36:head pool_migration_watermark=1:f1c96fa4:::trial11917929-36:head
* The op waits in "waiting for degraded object", resent 36 times (RETRY=36 by 04:26).
* 04:20:32 the target refuses the source's reservation, and the source suspends:
    C_PoolMigrationReservationCallback::finish() ERROR: reservation failed with r=-28
    on_pool_migration_source_suspended in_flight=0 pending_deletes=0
    enter Started/Primary/Active/NotMigrating
* 04:32:53 (e2256) trial11917929-36 finally migrates to target PG 2.f, and client.4823.0:269,
  :270 and :271 are applied there. Op 74 completes after 44 minutes.

The control run, the same job without migration, passed:
https://pulpito.ceph.com/jamiepryde-2026-11-26_22:40:44-rados-wip-jamiepryde-pool-migration-fix-pack-1-261126-distro-default-trial/798779/

In this job the reservations kept failing because 'osd debug reject backfill probability: .3'
(set by thrashers/minsize_recovery, careful, default and fastread) is applied in
try_reserve_recovery_space(), which RepNotRecovering::react(RemotePoolMigrationRequest)
calls on every target shard (src/osd/PeeringState.cc:7171). For a 6+3 pool all 8 other shards
must pass, about 6% per attempt. That is test injection, but a target that is genuinely too
full blocks writes the same way.

Why the block exists: a client delete of the watermark object advances the watermark
(consider_updating_migration_watermark()) before the target has removed a partial copy left
by the interrupted attempt. The target's cleanup on the next reservation
(pool_migration_target_delete()) starts from the new watermark, so that copy would survive
below the watermark and the deleted object would come back. Only a delete is a problem: other
writes leave the watermark where it is, and the cleanup removes the stale copy.

A possible fix: don't advance the watermark while new_pool_migration_interval is set, and
drop the write block. While the flag is set no copy has started in the interval, so a delete
of the watermark object can only come from a client, and the migration's own source deletes
are unaffected. The target's cleanup then starts from the deleted object's position and
removes the stale copy. It still needs checking that recover_pool_migration() handles a
watermark object that no longer exists. Blocking only deletes is not enough on its own: a
rollback (_rollback_to) or a cls method can delete the head, so whether an op deletes is not
known before it runs.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

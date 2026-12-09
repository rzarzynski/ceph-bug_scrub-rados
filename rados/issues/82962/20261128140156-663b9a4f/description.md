<pre>
Pool migration (https://github.com/ceph/ceph/pull/69112, not merged yet) suspends a source PG's migration in `MigratingSource::suspend_migration()`. If copies are still in flight, `PrimaryLogPG::on_pool_migration_source_suspended()` sets the quiesce reason SUSPEND_NEEDED and returns. When the last copy drains, `handle_pool_migration_quiesce_complete()` completes the suspension and clears PG_STATE_MIGRATING.

A deferral with no delay can end before the drain does. The preempt callback of the local reservation is `DeferPoolMigration(0.0)`, and `MigratingSource::react(const DeferPoolMigration &)` schedules DoPoolMigration after that delay. If the local reservation is granted again at once, the PG enters MigratingSource again while the copy is still in flight. That session's recovery finds the PG quiescing and starts nothing ("quiescing (reason=3), skipping new migration work"). When the copy finishes, the end of the drain completes the old suspension and clears PG_STATE_MIGRATING, and nothing queues recovery again. The PG stays in MigratingSource, reported as active, and the migration never finishes.

Seen in qa/standalone/mon-stretch-pool/mon-stretch-pool-migrate.sh TEST_num_zones_during_migration, in a test branch of https://github.com/ceph/ceph/pull/72643 and https://github.com/ceph/ceph/pull/72644 on top of pool migration: https://pulpito.ceph.com/aainscow-2026-11-04_22:39:22-rados:standalone-wip-aainscow-stretch-poolmig-qa-261104b-distro-default-smithi/717676/

The test changed the source pool's num_zones during the migration, and the recovery this started preempted the local reservation of source PG 1.fs0 on osd.2 while the copy of obj58 was in flight:

23:48:58.123 pool migration copying 1:f11aef48:::obj58:head
23:48:58.222 state<Started/Primary/Active/MigratingSource>: defer pool migration, retry delay 0
23:48:58.222 on_pool_migration_source_suspended waiting for 1 in-flight migrations to drain
23:48:58.222 enter Started/Primary/Active/WaitLocalPoolMigrationReserved
23:48:58.222 enter Started/Primary/Active/MigratingSource
23:48:58.223 recover_pool_migration quiescing (reason=3), skipping new migration work
23:48:58.345 C_Migrate::finish quiescing mode (reason=3), treating as failure for 1:f11aef48:::obj58:head
23:48:58.345 handle_pool_migration_quiesce_complete drain complete, completing suspension

After that the PG only renewed its leases until the job ended 15 minutes later, and wait_for_migration timed out. The same window exists after the other suspend_migration() calls whose retry can come back at once.

Fix: at the end of a SUSPEND_NEEDED drain, if the PG is migrating again (`recovery_state.is_migrating()`, set when MigratingSource is entered and cleared when it exits), queue recovery instead of completing the suspension. The suspension has already released the target reservation, so recovery requests a new one and the migration carries on.

A standalone reproducer, qa/standalone/osd/osd-pool-migration-defer-in-flight.sh, holds a copy in flight and forces the preempt and re-grant; it fails without the fix and passes with it.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

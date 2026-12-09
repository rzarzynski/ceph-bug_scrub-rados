<pre>
Not reproduced on main. This comes from one sighting on a downstream test build and from reading
the code of main (e5f41038914), and is filed so that it is not lost.

What was seen

In fault-injection testing of a vstart cluster, on a downstream build that carries pool migration,
the balancer moved a PG of a migration's target pool (pg-upmap-items, osd 3 -> 7) while the pool
was being migrated to. The migration finished a minute later: the source pool was empty and the
pool no longer showed a migration. That PG still reported active+clean+migration_wait when the
run ended, 22 minutes after the migration. The OSD logs were at debug level 1, so what happened
on that PG is not known.

What the code does

A target PG holds its reservations in MigratingTarget. When one of them is preempted (a recovery
or backfill reservation does that, see https://tracker.ceph.com/issues/83652):

  PeeringState::MigratingTarget::react(const RemotePoolMigrationRevoked &)
    ps->state_set(PG_STATE_MIGRATION_WAIT);
    pl->on_pool_migration_target_suspended(false);  // pool_migration_reservations_granted_target = false
    migration_release_reservations();
    return transit<Clean>();

The source PG is not told. It finds out when its next copy-from to this PG is refused; it then
asks for the reservation again, and the constructor of MigratingTarget clears the flag. That path
works. A run on main of 30 November (10bcb6d9422), primary of target PG 6.0, with the revoke
while a copy was in flight:

  00:08:57.236 active+migration_wait] enter Started/Primary/Active/MigratingTarget
  00:09:16.109 active+migrating] do_peering_event: epoch_sent: 33 epoch_requested: 33 RemotePoolMigrationRevoked
  00:09:16.109 active+migration_wait+migrating] on_pool_migration_target_suspended toofull=0
  00:09:16.109 active+migration_wait] enter Started/Primary/Active/Clean
  00:09:36.503 active+clean+migration_wait] copy_from with pool migration flag but target is not in migrating state
  00:09:36.505 active+clean+migration_wait] do_pg_op target CEPH_OSD_OP_PG_POOL_MIGRATION_RESERVE
  00:09:36.505 active+migration_wait] enter Started/Primary/Active/WaitRemotePoolMigrationReserved
  00:09:36.505 active+migration_wait] enter Started/Primary/Active/MigratingTarget
  00:09:37.306 active+migrating] exit Started/Primary/Active/MigratingTarget

and the PG was active+clean after the migration.

If the revoke arrives after the source's last copy to this target PG, there is no next copy. The
source sends only CEPH_OSD_OP_PG_POOL_MIGRATION_RELEASE, and the target does nothing with it,
because the revoke has already cleared pool_migration_reservations_granted_target:

  case CEPH_OSD_OP_PG_POOL_MIGRATION_RELEASE:
    if (pool_migration_reservations_granted_target) {
      stop_target_pool_migration();
      pool_migration_reservations_granted_target = false;
    }

A StopTargetPoolMigration event would not clear the flag either: the PG is in Clean, where the
event goes to Active::react(const StopTargetPoolMigration&), which only resets
pool_migration_target_reservation_requested. PG_STATE_MIGRATION_WAIT then stays set until the PG
leaves Active (a new interval) or is asked for a migration reservation again.

Effect

- The PG reports active+clean+migration_wait with no migration running.
- By reading only, not observed: SnapTrimmer::permit_trim() and NotTrimming::react(const KickTrim&)
  refuse to trim while PG_STATE_MIGRATION_WAIT is set, so removed snapshots would not be trimmed
  on that PG until it peers again.

What was tried

Five attempts on main of 30 November (10bcb6d9422) with a vstart cluster: a source and a target
pool of one PG each, osd_max_backfills 1, and a pg-upmap-items on a third pool so that its
backfill preempts the target's reservation. One attempt produced the revoke, while a copy was in
flight (the log above). In one the migration finished before the test interfered, and in three
the delay injected to widen the window (osd_debug_inject_dispatch_delay on an OSD of the source
PG) also kept the copies from running. None placed the revoke between the last copy and the
release. That window is short: after its last copy to a target PG the source deletes the copied
object and then sends the release.

Possible fix (not written, not tested)

Clear PG_STATE_MIGRATION_WAIT on the target when the release arrives, whether or not the
reservation is still held, or when the pool stops being a migration target. The state machine
half (MigratingTarget, RemotePoolMigrationRevoked, then the release) could be shown in
src/test/osd/TestPeeringState.cc, which already drives a PG into MigratingTarget.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

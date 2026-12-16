<pre>
A source PG that has sent a reservation request to its target PG and then
changes interval does not withdraw the request. The target grants it later and
holds its reservations in MigratingTarget for a source that has given it up.
With osd_max_backfills = 1 this closes a cycle of reservations and the
migration stops for good.

c7433fccdb0 (on Connor's pool-migration-fix-pack-2 branch) already sends a
RELEASE for a request that has not been granted yet, but only from
pool_migration_release_target_reservation(): on suspension or deferral
(MigratingSource::suspend_migration()), on a switch to another target PG and at
the end of the migration. An interval change does not go there.
PrimaryLogPG::on_change() only calls cancel_pool_migration_reservation_op(),
which cancels the source OSD's own Objecter op, and MigratingSource::exit()
sends nothing.

Seen in a vstart cluster on vossi01 (6 OSDs, osd_max_backfills 1, a 16-PG
replicated pool migrating to 16 PGs, mon_pool_migration_max_pg_ratio 0.5),
marking a random OSD down every few seconds for 120s while the pool migrates:
- pool migration fix pack 1 (05bb79265fb): 3 of 15 runs
- fix pack 1 + Connor's fix pack 2 (f8d9389bf2d): 1 of 12 runs

The fix pack 2 run, source PG 2.5 and target PG 3.5 (primary osd.5):

  14:52:36.193 osd.3 2.5  sending reservation request to pg 3.5 (e106)
  14:52:36.193 osd.5 3.5  do_pg_op target CEPH_OSD_OP_PG_POOL_MIGRATION_RESERVE
  14:52:36.193 osd.5 3.5  enter Started/Primary/Active/WaitRemotePoolMigrationReserved
  14:52:41.221 osd.3 2.5  new interval (e111): an OSD of its acting set marked down
  14:52:41.229 osd.5 3.5  enter Started/Primary/Active/MigratingTarget
  14:52:41.229 osd.5 3.5  on_pool_migration_target_reserved
  14:52:42.278 osd.3 2.5  enter Started/Primary/Active/WaitLocalPoolMigrationReserved
  (no RELEASE from 2.5 reaches 3.5; nothing changes until the cluster is
  stopped)

The recovery reservations at the end (dump_recovery_reservations):

  osd.3 local:   held 2.b   queued 2.5, 2.7
  osd.3 remote:  held 3.5   queued 3.b
  osd.4 remote:  held 3.5
  osd.5 remote:  held 3.5

  2.5 waits for osd.3's local slot, held by 2.b
  2.b waits for its target 3.b
  3.b waits for osd.3's remote slot, held by 3.5
  3.5 holds a grant for 2.5

Fix pack 1 fails the same way (there, source 2.c changed interval twice while
its request to 3.c was queued, and 3.c granted it ten seconds later).

Possible fix: withdraw the request on an interval change too, the way
pool_migration_release_target_reservation() does on a suspension: send the
RELEASE from on_change() (or from MigratingSource::exit()) while
pool_migration_target_pg is set. c7433fccdb0 notes that a RELEASE that overtakes
its RESERVE is not fenced; a per-request id, or the source's interval in the
request, would cover both.

Reproducer: check i06 of pool-migration-test-scripts/test-fix-pack-1-verify.sh.
Logs are kept on vossi01.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

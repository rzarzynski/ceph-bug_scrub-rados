<pre>
Pool migration (https://github.com/ceph/ceph/pull/69112, not merged yet) adds
`OSDMonitor::preprocess_pg_migrated_pool()`. It looks up the source pool with the pending-aware
`have_pg_pool()` and `get_pg_pool()`, which return `pending_inc.new_pools[pool]` when it is there.

Preprocess runs on every monitor, but only the leader keeps `pending_inc` up to date: `create_pending()` runs
only on the leader, and nothing clears `pending_inc` when a monitor stops being leader (OSDMonitor has no
`discard_pending()`). A monitor that lost the leadership after a change to the source pool, and before its
next `create_pending()`, keeps that old copy of the pool. It then checks every MOSDPGMigratedPool against the
old `migrating_pgs` and ignores (no_reply) the messages for PGs that started migrating later. The OSD sends
MOSDPGMigratedPool once, when the PG finishes, so the leader never learns that the PG is done, schedules no
more PGs, and the migration never finishes.

Seen in qa/standalone/mon-stretch/mon-stretch-pool-migrate.sh TEST_one_zone_ec_to_two_zones, in a test branch
of https://github.com/ceph/ceph/pull/72643 and https://github.com/ceph/ceph/pull/72644 on top of pool
migration:
https://pulpito.ceph.com/aainscow-2026-11-02_07:56:14-rados:standalone-wip-aainscow-stretch-poolmig-qa-261030-distro-default-smithi/703685/

`ceph osd pool migrate` to a pool over two zones committed osdmap e67 together with a monmap change, so the
monitors bootstrapped before mon.a, the leader, ran `create_pending()`, and mon.b won the next election. At
e82 osd.1 sent MOSDPGMigratedPool for 1.3 to mon.a, which still had e67's pending copy of pool 1
(migrating_pgs [1.7]) and logged "preprocess_pg_migrated_pool pg_num 1.3 is not migrating to 2". PGs 1.2-1.0
never started and wait_for_migration timed out.

Any monitor that loses the leadership between a change to the source pool and its next `create_pending()`
keeps such a copy. In this test the monmap change in the same update made that window certain.

Fix: read the committed map in `preprocess_pg_migrated_pool()` (`osdmap.have_pg_pool()`,
`osdmap.get_pg_pool()`), as the other preprocess functions do. Then let `prepare_pg_migrated_pool()` ignore a
PG that the pending map no longer lists as migrating (a duplicate in the same update) instead of asserting on
it.

Raised by Claude Code
</pre>

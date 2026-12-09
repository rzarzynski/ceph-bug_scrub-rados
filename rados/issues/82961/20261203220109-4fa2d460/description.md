<pre>
Since https://github.com/ceph/ceph/pull/66323 (#73897), a repeer of an erasure coded PG sets a pg_temp of the primary padded with holes to the pool size, for example [1,NONE,NONE]. After peering, the primary asks the monitor to remove that pg_temp.

If a second repeer reaches the monitor in the same pending osdmap epoch as that request, it proposes the same pg_temp again and replaces the pending removal. The acting set does not change, so no new interval starts. The PG stays in WaitActingChange, remapped with acting [1,NONE,NONE], until something else changes its mapping.

This window lasts until the next proposal. The monitor tick proposes pending pg_temp changes, so the window is at most mon_tick_interval. Teuthology workunits set CEPH_CLI_TEST_DUP_COMMAND, which sends every command twice, so each `ceph pg repeer` in a workunit is two repeers.

Seen in qa/standalone mon-stretch-pool on a stretch PR merge test, where the two copies of one repeer reached the monitor in the same millisecond:
https://pulpito.ceph.com/aainscow-2026-11-06_19:43:29-rados:standalone-wip-aainscow-stretch-poolmig-qa-261106f-distro-default-smithi/724268/

Recreated deterministically on main (3f6447e3319) by stretching the window with mon_tick_interval 60 and paxos_propose_interval 10, then sending the second repeer 1 s after the first. Two of two jobs stuck with pg_temp 1.0 [1,NONE,NONE]:
https://pulpito.ceph.com/aainscow-2026-11-09_09:23:11-rados:standalone-main-distro-default-smithi/

Replicated pools are not affected, because the second repeer of a replicated PG picks a different OSD and still changes the acting set.

Fix: when the pg_temp a repeer would set matches the current acting set, remove the pg_temp instead. A standalone test, TEST_repeer_twice_on_ec_pool, holds the pending map open and repeers twice in one epoch; it fails on main and passes with the fix:
https://pulpito.ceph.com/aainscow-2026-11-09_10:55:43-rados:standalone-wip-aainscow-repeer-twice-261109-distro-default-smithi/
https://github.com/ceph/ceph/pull/72643 (pools over zones, not merged yet) carries the same fix, so whichever merges second needs a trivial rebase.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

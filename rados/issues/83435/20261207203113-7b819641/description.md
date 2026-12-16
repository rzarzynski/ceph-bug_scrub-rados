<pre>
After a pool migration completes, the peon monitors keep reporting slow ops for the OSDs' migration-completion messages,
and the count and age only grow:

    mon.b@1(peon) e4 get_health_metrics reporting 1 slow ops, oldest is osd_pg_migrate_pool( migration_target 4 pg 3.1c)
    ...
    HEALTH_WARN 20 slow ops, oldest one blocked for 1454 sec, daemons [mon.b,mon.c] have slow ops.

First report 2 minutes after the migration started, still growing 25 minutes after it finished (26 ops, 1456 s); the
leader is quiet. Seen in both jobs of a cephadm upgrade run on main 0cb54484949 (+ PR 73794, which does not touch this
path), 2026-11-20:
  http://pulpito.front.sepia.ceph.com/aainscow-2026-11-20_14:08:17-upgrade:umbrella-x:pool-migration-wip-aainscow-poolmig-bit54-qa3-261120-distro-default-smithi/775445/
  http://pulpito.front.sepia.ceph.com/aainscow-2026-11-20_14:08:17-upgrade:umbrella-x:pool-migration-wip-aainscow-poolmig-bit54-qa3-261120-distro-default-smithi/775448/

Cause: OSDMonitor::prepare_pg_migrated_pool() updates pending_inc and returns true without wait_for_finished_proposal()
or mon.no_reply(op). For a message that an OSD sent to a peon, the peon forwarded it to the leader and keeps the routed
request until the leader replies or calls no_reply(); neither happens, so the request sits in the peon's op tracker and is
reported as a slow op for good. preprocess_pg_migrated_pool() does call no_reply() on the paths it handles itself, which
is why only the messages that reached prepare are stuck. Other one-way OSD messages (pg_created, pgtemp, beacons) end
their prepare with wait_for_finished_proposal(op, ...) or no_reply().

Effect: permanent SLOW_OPS warning on every cluster that has migrated a pool while an OSD talked to a peon, until the
monitors are restarted.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

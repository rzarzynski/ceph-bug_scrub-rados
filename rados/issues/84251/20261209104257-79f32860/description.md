<pre>
When qa/tasks/daemonwatchdog.py barks it SIGTERMs every daemon, monitors included, before it records why.
The next `timeout 120 ceph ...` command of any task then exits 124 and teuthology reports that as the job's
failure_reason, e.g. 'Command failed on trialNNN with status 124: ... timeout 120 ceph --cluster ceph pg
dump --format=json'. The real cause is only in teuthology.log ('The WatchDog barked due to ...').

In RADOS main runs 11-10..12-07, 12 of 37 runs have at least one such job. Four checked: 812622 (thrasher
'check for active or peered', #76298), 824590 (osd.14 failed), 826443 (BlueStore abort), 826683
(ceph_assert(m) in get_all_avail_shards, #83357).

Fix: record the bark reason as the job's failure_reason when the watchdog barks, unless one is already set.
Branch https://github.com/aainscow/ceph/tree/wip-daemonwatchdog-bark-reason.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

<pre>
'ceph osd force_recovery_stretch_mode --yes-i-really-mean-it', run in degraded stretch mode while
a monitor of the lost site is still down, crashes the leader:

  ceph_assert(0 == "how did we try and do stretch recovery while we have dead monitor buckets?")
  in Monitor::go_recovery_stretch_mode() (src/mon/Monitor.cc)

With 3 monitors (one per site plus the tiebreaker) only the tiebreaker is left, so quorum is
lost. doc/rados/operations/stretch-mode.rst ("Forcing Recovery Stretch Mode") suggests the command
"if that does not happen or you want to enable recovery mode early", so it is likely to be run
before the lost site is fully back.

Reproducer: 3 mons (mon.a in zone iris, mon.b in zone pze, tiebreaker mon.c, election strategy
connectivity), 4 OSDs (2 per zone), a replicated rule stretch_rule that takes 2 hosts from each
zone, two pools on it with size 4, and
  ceph mon enable_stretch_mode c stretch_rule zone
Then kill mon.b, osd.2 and osd.3, run 'ceph osd down osd.2 osd.3', wait for degraded stretch mode
(degraded_stretch_mode 1, recovering_stretch_mode 0), and run
  ceph osd force_recovery_stretch_mode --yes-i-really-mean-it
The command does not return (stopped by a 60 s timeout), mon.a has exited with the assert above
in its log, and only mon.c is still running.

Expected: the command fails with an error saying that recovery stretch mode cannot start while
the monitors of a site are down, as the command's help text says it needs "all monitor buckets
are up".
Actual: the leader asserts, and the cluster loses quorum.

Cause: the command's handler in OSDMonitor::prepare_command_impl() (src/mon/OSDMonitor.cc) calls
mon.go_recovery_stretch_mode() directly, and go_recovery_stretch_mode() asserts if
dead_mon_buckets is not empty. Since #57017 the automatic path in
OSDMonitor::update_from_paxos() checks that dead_mon_buckets is empty before calling it, but the
command path does not.

Also by code reading: outside degraded stretch mode, or without stretch mode,
go_recovery_stretch_mode() returns without doing anything and the command still replies
"Triggering recovery stretch mode", as force_healthy_stretch_mode did (#81429).

No fix yet.
</pre>

<pre>
A monitor that is not in the monmap, or that was started with
--set-crush-location and has a different location in the monmap, sends an
MMonJoin to the leader rank from a peer's probe reply
(Monitor::handle_probe_reply()), and after an election to the leader
(Monitor::finish_election()). When that rank is its own, for example a
restarted leader whose peers still follow it, the monitor sends the join to
itself. The join waits until the monitor is readable and, once the monitor is
back in quorum as a peon, is forwarded to the leader.

By then the leader has usually applied the join, and
MonmapMonitor::preprocess_join() logs "already have <name>" and returns true
without calling mon.no_reply(op). The peon keeps the routed request and resends
it after every election, so the op never completes:

  2 slow ops, oldest one blocked for 990 sec, mon.c has slow ops

If the forwarded join is the one the leader applies (prepare_join() does not
reply either), the peon resends it after the election that the monmap change
causes, and the leader then ignores it as above.

Seen while replaying Rook's stretch cluster commands against a local test cluster
whose monitors were started with --set-crush-location zone=<zone>: mon.c
reported SLOW_OPS until it was restarted. The code is the same on main.

Other services call no_reply() on messages they ignore so that the forwarding
monitor drops its routed request (#24180, #24322, #46914, #55101).
preprocess_join() should do the same.
</pre>
Raised by Claude Code (https://claude.com/claude-code).

<pre>
Replacing the stretch mode tiebreaker with a new monitor in the same zone, as
Rook does when it fails over the arbiter monitor, succeeds the first time and
fails when the same command runs again:

  $ ceph mon set_new_tiebreaker f
  Error EINVAL: mon.f has location a, which matches mons a on the zone dividing
  bucket for stretch mode. Pass --yes-i-really-mean-it if you're sure you want
  to do this.(You really don't.)

The location check in MonmapMonitor::prepare_command() skips the new monitor
and the current tiebreaker. On the first run the current tiebreaker is the old
arbiter a, so there is no conflict and tiebreaker_mon becomes f. On a second
run the current tiebreaker is f, so a, still in the monmap and in the same
zone, counts as a conflict.

The command can run twice without the user repeating it:
- on main, the MonMap change starts an election that loses the command's reply,
  and the command is dispatched again (#81930);
- clients resend commands after a reconnect (#76942);
- teuthology's CEPH_CLI_TEST_DUP_COMMAND sends every successful command a
  second time to check that it is idempotent.

Seen while replaying Rook's arbiter failover (failoverMon: mon dump,
mon set_new_tiebreaker f, mon remove a) against a local test cluster: the
command returned EINVAL, but the next mon dump had tiebreaker_mon f and
disallowed_leaders f. Rook stopped the failover before removing the old
arbiter; its next reconcile recovered. The code is the same on main.

set_new_tiebreaker should reply success without a change when the named
monitor is already the tiebreaker.
</pre>
Raised by Claude Code (https://claude.com/claude-code).

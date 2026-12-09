<pre>
During a rolling upgrade to main, a monitor built as Debug aborts when a client asks it for the command descriptions while the quorum leader still runs an earlier release.

A peon formats its leader's command list (leader_mon_commands) and the active manager's. Since 8dfb7b10f9e (https://github.com/ceph/ceph/pull/69429, #77251), dump_cmd_to_json() asserts that every "req" and "positional" value is exactly "true" or "false". Every released branch still has "req=fasle" in "osd pool application get"; only main has the typo fix (1f43c35096b). So the peon aborts:

  cmdparse.cc:198: void ceph::common::dump_cmd_to_json(...): Assertion `value == "true" || value == "false"' failed.
  #9  ceph::common::dump_cmd_to_json(... cmd="osd pool application get name=pool,type=CephPoolname,req=fasle ...")
  #10 ceph::common::dump_cmddesc_to_json(...)
  #11 Monitor::format_command_descriptions(...)
  #12 Monitor::handle_command

Release builds (NDEBUG) compile the assert out and read "fasle" as false, as before, so packages and containers are not affected. Debug builds are, e.g. vstart upgrade tests.

To reproduce: start 3 monitors from a Debug umbrella build, restart one peon from a Debug main build while the leader is still on umbrella, and run any ceph command against that peon.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

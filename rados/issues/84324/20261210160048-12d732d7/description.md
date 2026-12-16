h2. Failure

krbd:thrash with an EC 4+2 data pool (allow_ec_overwrites, not optimized) and
msgr-failures/osd-delay. Two jobs aborted the same way:

<pre>
/a/aainscow-2026-12-09_13:08:06-krbd:thrash-wip-aainscow-kport-pr3-qa-261208-wip-aainscow-kport-pr3-counters-261208-default-smithi/837504
  osd.5 pg[3.5s0] bad op order, already applied 536 > this 510
/a/aainscow-2026-12-09_13:08:06-krbd:thrash-wip-aainscow-kport-pr3-qa-261208-wip-aainscow-kport-pr3-counters-261208-default-smithi/837506
  osd.3 pg[3.2s0] bad op order, already applied 131 > this 130
</pre>

ceph_abort_msg("out of order op") in PrimaryLogPG::execute_ctx.

h2. Sequence (837504)

<pre>
13:58:33.854  osd_op(client.14310.0:510 3.5s0 3.3a3aef45 ondisk+write) 408+0+0
13:58:33.910  osd_op(client.14310.0:536 3.5s0 3.3a3aef45 ondisk+write) 408+0+0
13:58:33.922  client session closed (injected socket failure)
13:58:33.998  osd_op(client.14310.0:510 ... ondisk+retry+write), then :536 retry
13:58:33.998  bad op order, already applied 536 > this 510
</pre>

Neither op produced a sub-write or a pg_update_log_missing message, and the PG
version did not move. Both were update_log_only (no-op or error) writes. The
client resent in tid order. The OSD ran 510 a second time.

h2. Cause

update_log_only writes are logged by submit_log_entries(). That function sets
projected_last_update but never adds the entries to projected_log. Only
issue_repop() does that. merge_new_log_entries(), the peer messages and the
local transaction all run inside pgbackend->call_write_ordered(). On
ReplicatedBackend that runs at once. On EC (both ECCommonL::RMWPipeline and
the optimized ECCommon via ECExtentCache::add_on_write) it is deferred until
earlier in-flight writes move on. Until then the entry is in neither
projected_log nor the pg log. A resent copy of the op therefore passes
check_in_progress_op() and runs again, after newer ops from the same client.

Effect without osd_debug_op_order: a client op runs again after newer ops.
Example (from code reading, not reproduced): a delete that fails with ENOENT,
then a write that creates the object. After a resend the delete is not seen
as a dup and removes the new object. The write is seen as a dup and is acked
without running again.

Injected osd-to-osd delays keep EC writes uncommitted for longer, which widens
the window. Socket failures cause the resends. osd_debug_op_order is on in all
teuthology jobs and is not ignorelisted. The rados EC thrash suites use the
same msgr-failures facets.

h2. Possible fix direction

Make log-only entries visible to dup detection when they are submitted. For
example, add them to projected_log in submit_log_entries() as issue_repop()
does, or have check_in_progress_op() consult log_entry_update_waiting_on.
Then a resent copy waits in waiting_for_ondisk instead of running again.

Affected versions: observed on main (v22.0.0-1625-g9ac345a9, test build on
v22.0.0-1612-ga5e1edf83a9). From code reading, the gap exists for EC pools
with overwrites in all supported releases.

Related: #64192, #60596.

Raised by Claude Code

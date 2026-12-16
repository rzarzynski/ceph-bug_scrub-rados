h2. Failure

<pre>
/a/aainscow-2026-12-09_13:08:06-krbd:thrash-wip-aainscow-kport-pr3-qa-261208-wip-aainscow-kport-pr3-counters-261208-default-smithi/837511
</pre>

krbd:thrash, EC 4+2 with allow_ec_optimizations, msgr-failures/fastclose,
mapgap thrasher.

osd.1 (primary of pg 3.3s4, PG backfilling):
<pre>
  PrimaryLogPG.cc: 12318: FAILED ceph_assert(waiting_for_ondisk.begin()->first == repop->v)
  eval_repop <- ECCommon::RMWPipeline::finish_rmw <- try_finish_rmw
             <- ECBackend::handle_sub_write_reply <- do_request
</pre>

h2. Sequence

<pre>
37.402  client.13111 sends tids 72..95 on one session
37.810  session closed (injected socket failure)
37.814  tid 81 (delete, ENOENT) -> log-only entry 757'10774, rep_tid 65302, sent to all 5 peer shards
37.814  tid 82 (zero 159744~4096) -> partial write 757'10775, sub-write 65303 sent to shards 0, 3, 5 only
37.830  client resends tids 72..95 (retry); 37.938: do_op_impl dup ...:81 version 757'10774, ...:82 version 757'10775
        -> both go into waiting_for_ondisk
37.822-37.858  shards 0, 3 and 5 ack both 65302 and 65303
38.058  shard 2 acks 65302
38.150  shard 1 (about 430 ms behind) acks older ops; finish_rmw completes 10772, 10773 and then 10775
38.153  eval_repop(10775): waiting_for_ondisk front is 10774 (dup of tid 81) -> assert
38.158  shard 1's ack for 65302 arrives
</pre>

h2. Cause

Log-only entries from submit_log_entries() complete when every
acting/backfill shard has replied (log_entry_update_waiting_on).
RMW-pipeline writes complete in pipeline order, but a Fast EC partial write
only waits for the shards it writes to. With replicated pools and legacy EC,
every write goes to every shard, so per-connection ordering keeps log-only
and write completions in version order. With Fast EC partial writes it does
not. A later partial write can commit before an earlier log-only entry that
is still waiting on a slow, unrelated shard. eval_repop() assumes
waiting_for_ondisk is drained in version order, so it asserts whenever a
resent op is waiting on the earlier version.

Without dup waiters, the same reordering only changes the order of client
replies.

h2. Possible fix direction

Either order log-only completions with the RMW pipeline on Fast EC, or have
eval_repop() release waiting_for_ondisk only up to the oldest uncommitted
repop (for example, from the repop_queue front loop).

Affected versions: observed on main (v22.0.0-1625-g9ac345a9). The same assert
and backtrace were reported on 20.2.4 Tentacle with Fast EC RBD pools (note
of 2026-10-29 on #81754). Likely all releases with allow_ec_optimizations.

Related: #60596 (same assert, replicated backend, telemetry), #81754.

Raised by Claude Code

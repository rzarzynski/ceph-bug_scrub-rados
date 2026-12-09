h3. Summary

With @allow_ec_optimizations@, peering can keep a shard that is behind the log tail in the acting set, or choose it as an async recovery target, without making it a backfill target. @activate()@ then resets that shard to empty (@last_backfill@ MIN), but no backfill runs because the shard is not in @backfill_targets@. The PG goes active+clean one shard short, and the first write to it crashes the primary:

<pre>
src/osd/PrimaryLogPG.cc: 578: FAILED ceph_assert(is_backfill_target(peer))

 ceph version 20.2.4-1-g9c87db48603 (9c87db48603b9be1e965965d4527ff4d382288d3) tentacle (stable - RelWithDebInfo)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x133) [0x55e4a00ee8eb]
 2: /usr/bin/ceph-osd(+0x3d0135) [0x55e4a0049135]
 3: (ECCommon::RMWPipeline::cache_ready(ECCommon::RMWPipeline::Op&)+0x77a) [0x55e4a060e9ca]
 4: (ECExtentCache::cache_maybe_ready()+0x3af) [0x55e4a063097f]
 5: /usr/bin/ceph-osd(+0x7f9cab) [0x55e4a0472cab]
 6: (ECCommon::ReadPipeline::kick_reads()+0x4f) [0x55e4a0605f7f]
 7: /usr/bin/ceph-osd(+0x983cda) [0x55e4a05fccda]
 8: (ECCommon::ReadPipeline::complete_read_op(ECCommon::ReadOp&&)+0x85) [0x55e4a05f2515]
 9: (ECBackend::handle_sub_read_reply(pg_shard_t, ECSubReadReply&, ZTracer::Trace const&)+0x1f43) [0x55e4a062ccf3]
 10: (ECBackend::_handle_message(boost::intrusive_ptr<OpRequest>)+0x95) [0x55e4a061dae5]
 11: /usr/bin/ceph-osd(+0x7d3b5b) [0x55e4a044cb5b]
 12: (PGBackend::handle_message(boost::intrusive_ptr<OpRequest>)+0x4a) [0x55e4a044fc1a]
 13: (PrimaryLogPG::do_request(boost::intrusive_ptr<OpRequest>&, ThreadPool::TPHandle&)+0x69d) [0x55e4a03961ad]
 14: (OSD::dequeue_op(boost::intrusive_ptr<PG>, boost::intrusive_ptr<OpRequest>, ThreadPool::TPHandle&)+0x1b3) [0x55e4a02d5783]
</pre>

The build is v20.2.4 plus a build-only change (compile flags for the bundled opentelemetry-cpp); @src/osd@ is v20.2.4. The peering code involved is unchanged in main.

The trigger needs data shards that go unwritten for longer than the PG log, e.g. small objects rewritten in place or overwrites concentrated in one chunk, plus a slow shard during a restart.

h3. Reproduction

* 11 hosts x 5 OSDs (bluestore), 8+3 jerasure pool, host failure domain, stripe_width 32 KiB, @allow_ec_overwrites@ and @allow_ec_optimizations@, 512 PGs.
* 11 RBD clients on prefilled 3 GiB images, fio @rw=randwrite bs=4k blockalign=32k iodepth=32@. Every write covers chunk 0 only, so it lists shard 0 and the parity shards. Data shards 1-7 fall behind the log tail while pwlc still covers them.
* SIGKILL all 55 OSDs under load, then restart them host by host, 5 s apart, with the clients still writing.
* On the five OSDs of the first host to restart, from boot until every PG has re-activated: @ms_inject_delay_type=osd@, @ms_inject_delay_max=3@, @ms_inject_delay_probability=1@. This stands in for a slow shard: it keeps the first write of an interval from rolling forward before another shard's up map arrives.
* @debug_osd 10@ during the restart. Detection: match each "starting backfill to osd.N(s)" cluster log line with the last "choose_acting want=... backfill_targets=..." of that PG. If osd.N(s) is not a backfill target, the PG went clean with that shard empty.

|_. Build |_. Writes |_. Delay |_. Runs |_. PGs left clean with an empty shard |_. Asserts |
| v20.2.4 | uniform 4 KiB random | no | 3 | 0 | none |
| v20.2.4 | blockalign=32k | no | 5 | 0 | none |
| v20.2.4 | blockalign=32k | yes | 1 | 6 | 4 OSDs, should_send_op |
| v20.2.4 + first version of the fix (GetMissing check when a log arrives, only) | blockalign=32k | yes | 2 | 1 | 1 OSD should_send_op, 5 OSDs Stray::react(MInfoRec) (#79706) |
| v20.2.4 + proposed fix + our fix for #79706 | blockalign=32k | yes | 3 | 0 | none |

Without the delay the first write of the interval rolls forward within milliseconds, seconds before the returning shard's map arrives, and the race is not hit.

h3. What happens

PG 23.6as0 on v20.2.4, primary osd.3, shard 3 on osd.53 (times UTC):

<pre>
23:14:55.876 GetInfo          osd.53(3) last_update 24436'1059426; the primary's pwlc for shard 3
                              advances it: "pwlc can advance both to 24463'1104538"
23:14:56.960 choose_acting    want=[3,16,6,53,22,30,43,26,NONE,49,39] backfill_targets= (empty)
                              -> osd.53 is judged contiguous and stays in the acting set
23:14:58.521 proc_master_log  get-log shard osd.6(2), log (24531'1104539,24531'1104539],
                              crt 24463'1104538: shards 1-7 "pwlc rolled forward to
                              24531'1104539,24531'1104539"
23:15:00.199 GetMissing       proc_replica_log(osd.53): "cannot apply pwlc from 24531'1104539 to 24531'1104540"
23:15:00.426 activate         "starting backfill to osd.53(3) from (24373'1059093,24436'1059426] MAX
                              to 24531'1104540"
23:15:02.527                  Active/Clean
23:15:04.948                  first write: FAILED ceph_assert(is_backfill_target(peer))
</pre>

24531'1104539 was the first write of an interval in which shard 3 was down, so it listed every shard. It had not rolled forward on the primary when osd.53 came back, so @choose_acting()@ still worked from the older pwlc.

Three problems contribute:

# *pwlc changes between choose_acting() and activate().* GetInfo advances a peer's @last_update@ with the pwlc the primary has at that moment, and @choose_acting()@ decides on it. @proc_master_log()@ -> @consider_adjusting_pwlc()@ can then change pwlc so that it no longer covers the shard (above). Nothing re-checks the decision: the existing @ceph_assert(pi.last_update >= ps->info.log_tail); // or else choose_acting() did a bad thing@ in GetMissing runs before the shard's log arrives, and @activate()@ resets the shard.
# *Contiguity is judged against the wrong tail.* @choose_acting()@ passes @auth_log_shard@ to @calc_ec_acting()@, which compares each shard's @last_update@ with @auth_log_shard@'s log tail. With optimized EC the primary builds its log from @get_log_shard@, and GetLog extends it back only to @get_log_shard@'s tail. In one run (PG 23.d3, v20.2.4 + the first version of the fix) @auth_log_shard@ had a longer log, a shard behind the tail of the log the primary built was chosen as an async recovery target (@backfill_targets= async_recovery_targets=51(1)@), and @activate()@ reset it to empty in the same way. This one does not involve pwlc.
# *consider_adjusting_pwlc() rolls forward to (v, v).* It sets the pwlc of every shard whose range ends before v to (v, v), as if every entry up to v had been a full write. Partial writes in that range skipped some data shards; those shards lose the range that covers their own older @last_update@, look behind, and need a backfill when that @last_update@ is older than the log tail. Only an entry that wrote the shard should restart its range, as @partial_write()@ does when the entries roll forward. This comes from reading the code; it was not observed separately. It runs on the common path, where the log from @get_log_shard@ has no entries past the primary's.

h3. Proposed fix

PR: (link), three commits in @src/osd/PeeringState.{cc,h}@:

# GetMissing checks every acting and async recovery shard that is not a backfill target, on entry and again when its log arrives. If one is behind the log tail, it goes back to GetLog, where @choose_acting()@ makes the shard a backfill target. At most three times per interval; after that it logs at level 0 and carries on as before.
# For optimized EC, @calc_ec_acting()@ judges contiguity against the later of @auth_log_shard@'s tail and the tail the primary will have after GetLog (the earlier of its own tail and @get_log_shard@'s). This is conservative: a shard between the two tails is backfilled rather than recovered from the log.
# @consider_adjusting_pwlc()@ replays the primary's log entries up to v the way @partial_write()@ will: an entry that wrote the shard restarts the range, and one that skipped it extends the range. If the log does not hold every entry in that range, it falls back to (v, v) as before. When rolling back, it keeps the start of the range if that is not after v. The pwlc epoch is not touched, as before.

Results with these three commits on v20.2.4, plus a fix for the @olog.log.end()@ read in @proc_master_log()@ (#79706; PR #70149), 3 runs of the reproduction above:
* no PG left clean with an empty shard, and no asserts;
* 955 backfills, all to real backfill targets, and no PG stuck in peering;
* the GetMissing check sent 30 PGs back to GetLog and never reached its limit;
* the stricter contiguity tail applied 19 times.

Limits:
* Only three passing runs, on one cluster, pool and workload, with an injected delay.
* main also has "osd: pwlc was able to retain values larger than the last_update" (PR #71579) and "osd: Divergent logs for pure partial writes should roll back missing list when merged", which v20.2.4 lacks. The combination on main has not been run through this test.

h3. Related

* #79706 / PR #70149: proc_master_log() reads olog.log.end(). We hit it in the same test. The PR for this issue targets main on its own and merges cleanly with #70149. 
* Separate, to be filed on its own: after an OSD crash in these runs, a PG could be clean with one object missing on that OSD's shard, and the next sub-write touching the object aborted the OSD (BlueStore ENOENT on setattr). Not addressed here.

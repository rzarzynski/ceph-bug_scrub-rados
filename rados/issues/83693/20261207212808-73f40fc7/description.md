h3. Summary

On pools with @allow_ec_optimizations@ the primary often takes the authoritative log from a non-primary shard during peering. With the log it takes the whole @pg_stat_t@ of that shard and only then marks the stats invalid. A non-primary shard skipped by partial writes has stale stats, so the members that scrub does not recompute come from a stale copy: the I/O and recovery counters, the scrub errors and the omap stats.

The scrub errors are the worst part. In the reproduction below a PG with known deep scrub errors goes from @active+clean+inconsistent@ to @active+clean@ on a plain re-peer, with the same primary and the same acting set. @OSD_SCRUB_ERRORS@ disappears from the health while the damaged shard is still there.

This came up in the review of https://github.com/ceph/ceph/pull/74046 (#83304). That PR stops scrub from zeroing these members when it fixes invalid stats, but on this path the values it keeps are already the non-primary shard's.

h3. Details (main)

* @PeeringState::find_best_info()@ picks the shard to get the log from (@get_log_shard@) without excluding non-primary shards. If @last_update@ is the same (a non-primary shard gets it from pwlc), it prefers the shard with the longer log tail. The log tail of a non-primary shard skipped by partial writes lags behind, so that shard wins. In the reproduction the infos were @osd.0(1) (0'0,35'31]@, @osd.1(0) (35'20,35'31]@ and @osd.2(2) (35'20,35'31]@, and the primary osd.1 requested the log from @osd.0(1)@.
* @PeeringState::proc_master_log()@ calls @merge_log()@, and @PGLog::merge_log()@ does @info.stats = oinfo.stats@ (if @last_backfill@ is max). @oinfo@ is the info of the shard the log came from.
* Right after that, @proc_master_log()@ sets @stats_invalid@ if that shard is a non-primary shard and the head log entry was not written to it. The same happens when partially written entries are rolled forward and no shard has stats at @olog.head@ (ccbeb980515 reduced how often this happens, but the stats taken from @oinfo@ stay as they are).
* Non-primary shards only get stats with an @ECSubWrite@: @handle_sub_write()@ calls @update_stats(op.stats)@, which replaces the shard's whole @pg_stat_t@ with the primary's. Shards skipped by a partial write (@skip_transaction()@ in @ECCommon.cc@) get no sub-write and no stats, so their @pg_stat_t@ lags behind the primary's.
* Non-primary shards also clear their scrub error counters in @proc_primary_info()@ whenever they get the primary's info and their stats are valid. So a non-primary shard has either no scrub errors or the ones it got with the last write that reached it.

h3. Reproduction

* EC 2+1 pool with @allow_ec_overwrites@ and @allow_ec_optimizations@, one PG, short PG log (@osd_min_pg_log_entries=5@, @osd_max_pg_log_entries=10@, @osd_pg_log_trim_min=1@), @osd_scrub_invalid_stats=false@ so that no scrub fixes the stats in between.
* Write 10 objects of 64 KiB.
* Deep scrub, then damage the data of one object on the parity shard with @ceph-objectstore-tool@ (same size). Do one partial write (the first write in an interval goes to all shards) and deep scrub again. The PG has 2 deep scrub errors and is @inconsistent@.
* 20 partial writes of a few bytes at offset 100. They only change the first data chunk and the parity, so shard 1 is skipped.
* @ceph pg repeer@. The primary and the acting set stay the same.

Result on main 8fd56efde48:

|_. |_. before re-peer |_. after re-peer |
| state | active+clean+inconsistent | active+clean |
| stats_invalid | false | true |
| num_write | 31 | 11 |
| num_scrub_errors | 2 | 0 |
| num_deep_scrub_errors | 2 | 0 |
| OSD_SCRUB_ERRORS | yes | no |

The values after the re-peer are the stats @osd.0(1)@ got with the last write that reached it (35'11, before the second deep scrub). Log of the primary:

<pre>
osd.1 pg_epoch: 37 state<Started/Primary/Peering/GetLog>:  requesting log from osd.0(1)
osd.1 pg_epoch: 37 PeeringState::proc_master_log proc_master_log for osd.0(1): log((35'11,35'11], crt=35'11) missing(0 may_include_deletes = 1)
merge_log extending tail to 35'11
osd.1 pg_epoch: 37 PeeringState::proc_master_log invalidating stats for 1(0)
</pre>

In an earlier version of the test @num_read@ went back as well (14 to 9).

The re-peer is not needed to get there. In the same test every restart of the parity OSD by @ceph-objectstore-tool@ went the same way (@proc_master_log for osd.0(1)@ followed by @invalidating stats for 1(0)@), and @process_log_stats_invalidated@ on the primary was 4 before the re-peer.

h3. Impact

* Scrub errors found by a deep scrub are lost at peering and the PG is published as clean while the damaged objects are still there. With @osd_scrub_invalid_stats=true@ (default) the invalid stats only force a shallow scrub, which cannot see damaged data, so the PG stays clean until the next periodic deep scrub (@osd_deep_scrub_interval@, a week by default). The other direction follows from the same code but was not reproduced: if the non-primary shard got errors with a write after an older deep scrub, a PG can show as @inconsistent@ after the damage has been repaired.
* The cumulative counters (@num_rd@, @num_wr@, @num_*_recovered@, ...) step back at peering. The pool and cluster sums go backwards in the same way as described in #83304, just at peering time instead of at the end of the scrub.
* The omap stats (@num_omap_bytes@, @num_omap_keys@, @num_large_omap_objects@) are taken the same way. The test does not check them, because the deep scrub left @num_omap_keys@ at 0 on this EC pool even with omap keys set.
* It happens often. On a cluster with 4 EC 4+2 pools with @ec_optimizations@ (444 OSDs, 21.2.0), @process_log_stats_invalidated@ was 4-19 per OSD within ~8 h after a restart, and about 300 EC PGs had @stats_invalid=true@ at any time, almost all of them scrubbing (see #83304).

The object and byte counts are fixed by the forced scrub, the other members are not.

h3. Expected

When the primary takes stats from a shard whose stats are known to be stale, the members that scrub cannot recompute should not be taken from that shard. Possible directions:

* keep the primary's own values (or the most recent ones among the shards) for the cumulative counters and for the scrub error and omap members, and only take the members that the forced scrub will fix
* do not take the log (and the stats) from a non-primary shard only because its log tail is longer
* or make sure non-primary shards get the current stats even when a partial write skips them

Related: #83304, https://github.com/ceph/ceph/pull/74046

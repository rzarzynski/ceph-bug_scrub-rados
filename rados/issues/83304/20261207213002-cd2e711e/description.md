h3. Summary
 
When a scrub finishes on a PG whose stats are invalid (@stats_invalid@), or when it auto-corrects an accounting-only stat mismatch, the primary replaces the whole @pg_stat_t::stats@ with the scrub-computed collection:
 
<pre>
// src/osd/scrubber/PrimaryLogScrub.cc (v21.2.0)
130:  if (info.stats.stats_invalid) {
132:      stats.stats = m_scrub_cstat;        // stats_invalid path
223:          stats.stats = m_scrub_cstat;    // repair path
251:        stats.stats = m_scrub_cstat;      // "fixing stat mismatch (no object errors)" (f827e4dafc5)
</pre>
 
@m_scrub_cstat@ is only filled from @ScrubBackend@ (@scrub_backend.cc:2052@ @add_to_stats()@), i.e. object/clone/dirty/omap-object/whiteout counts and bytes. Every other field of @object_stat_sum_t@ is therefore reset to 0, in particular:
 
* @num_rd@, @num_rd_kb@, @num_wr@, @num_wr_kb@ (client I/O counters)
* @num_objects_recovered@, @num_bytes_recovered@, @num_keys_recovered@
* @num_deep_scrub_errors@, @num_large_omap_objects@, @num_omap_bytes@, @num_omap_keys@ (only re-populated by @emit_scrub_result()@ when the scrub is deep)
 
Pool and cluster sums are cumulative counters, so each such reset makes them go backwards.
 
h3. Impact
 
# *@ceph -s@ client I/O line disappears.* The mgr computes the cluster delta over @mon_stat_smooth_intervals@ (~12 s). A single reset PG makes @pg_sum_delta.num_rd/num_wr@ negative; @client_io_rate_summary()@ applies @floor(0)@ (@PGMap.cc:583@) and prints nothing, so the whole @io:@ section is missing. Same for @ceph osd pool stats@ per pool and for the @recovery:@ line (@PGMap.cc:523@) when recovery counters are reset.
# *Prometheus/Grafana pool throughput is wrong by orders of magnitude.* @rate()@ treats any decrease of @ceph_pool_rd*@/@ceph_pool_wr*@ as a counter restart and counts the full counter value as an increase.
# *Deep-scrub errors can be silently dropped (code inspection, not observed).* A shallow scrub on a PG with @stats_invalid@ zeroes @num_deep_scrub_errors@ in @_scrub_finish()@; @emit_scrub_result()@ does not restore it for shallow scrubs and recomputes @num_scrub_errors@ from shallow errors only; @prepare_stats_for_publish()@ then clears @PG_STATE_INCONSISTENT@ (@PeeringState.cc:4434@). @OSD_SCRUB_ERRORS@ / @PG_DAMAGED@ disappear until the next deep scrub, while the damaged object is still there. Large-omap health warnings and omap usage are dropped the same way.
 
h3. Why it is frequent with EC optimizations
 
On pools with @allow_ec_optimizations@, @PeeringState::proc_master_log()@ sets @stats_invalid@ when rolling forward from a non-primary shard (@PeeringState.cc:3581@, perf counter @process_log_stats_invalidated@ was 4-19 on each of 5 sampled OSDs ~8 h after their last restart, @update_stats_invalidated@ 0-25). @osd_scrub_invalid_stats=true@ (default) then forces a scrub (@pg_scrubber.cc:475@), and that scrub resets the counters. So every OSD restart on an EC-optimized pool turns into a wave of counter resets.
 
This is not a code regression: the stats_invalid branch in @PrimaryLogScrub::_scrub_finish()@ is identical in 20.2.4, and 21.2.0 invalidates *less* in @proc_master_log()@ than 20.2.4 (ccbeb980515). It became visible on this cluster because of peering: while OSDs were stable on 20.2.4 (0 OSD up/down changes in Prometheus for days) there were practically no resets; during and after the upgrade there were ~2,500 OSD up/down transitions within ~30 h (upgrade plus further intentional, operator-initiated OSD restarts; "marked itself down", no crashes). The only new code is the auto-fix path from f827e4dafc5 (21.x, 20.2.5), which copies the same wholesale overwrite into a new place.
 
h3. Environment
 
* 21.2.0 (b060042deb05), cephadm, upgraded from 20.2.4 on 2026-11-17
* 12 hosts, 444 OSDs, 7587 PGs, ~3.8 PiB stored
* 4 x EC 4+2 RBD data pools with @ec_overwrites,ec_optimizations@ (pools A-D, 7168 PGs) + several small replicated pools
* non-default: @osd_max_scrubs=5@, @osd_deep_scrub_interval=80d@
* @mgr_stats_period=5@ (autotune checked, not involved)
 
h3. Evidence
 
*1. Per-PG counters go backwards exactly at scrub end, always with @stats_invalid=true@ before.* @ceph pg dump pgs -f json@ sampled every ~2 s for ~5 min, every PG whose @num_read@/@num_write@ decreased between samples:
 
<pre>
pg     num_read        num_write       num_objects  num_bytes  stats_invalid  state
B.14a  3975   -> 0     3019   -> 110   unchanged    unchanged  true -> false  scrubbing -> clean
B.144  2305   -> 0     1992   -> 85    unchanged    unchanged  true -> false  scrubbing -> clean
A.351  266359 -> 0     322723 -> 260   unchanged    unchanged  true -> false  scrubbing -> clean
D.4f3  12553  -> 6     9411   -> 57    unchanged    unchanged  true -> false  scrubbing -> clean
D.506  4460   -> 2     4446   -> 114   unchanged    unchanged  (not sampled)  scrubbing -> clean
B.434  4381   -> 0     3136   -> 48    unchanged    unchanged  (not sampled)  scrubbing -> clean
</pre>
 
No resets were seen on replicated pools; their PGs keep counters in the millions, while EC PGs are in the low thousands to hundreds of thousands (counters reset at every scrub).
 
*2. Cluster delta goes negative and @io:@ disappears.* @ceph pg dump delta@ vs @ceph -s -f json@:
 
<pre>
08:11:03 status=[478,394]   delta(num_read,num_write)=[5795,4780]
08:11:06 status=[239,211]   delta=[-3946,-3517]
08:11:08 status=[null,null] delta=[-3946,-3517]
08:11:17 status=[53,0]      delta=[-7409,-8190]
08:11:19 status=[null,null] delta=[-537,-2323]
08:11:30 status=[969,589]   delta=[11748,7136]
</pre>
 
*3. Correlation with OSD restarts (Prometheus + mgr cluster log):*
 
<pre>
period                                   OSD up/down changes/6h  EC scrubs/6h  resets(ceph_pool_rd)/6h (EC pools)  pgmap lines without op/s
20.2.4 stable, osd_max_scrubs=3          0                       ~300          0-2                                 -
20.2.4 stable, osd_max_scrubs=5          0                       ~1000-1500    0                                   0 %
upgrade + further OSD restarts (~30 h)   85-626                  ~8600-9000    500-1200                            45-61 %
21.2.0, after restarts stopped           0                       ~600-1500     ~1000 (draining invalid PGs)        16-40 %
</pre>
 
More scrubbing alone (osd_max_scrubs 3 -> 5 on 20.2.4) did not cause any resets; peering did.
 
At any time ~300 EC PGs have @stats_invalid=true@, almost all of them in @scrubbing@.
 
*4. Prometheus @rate(ceph_pool_rd_bytes{pool=B}[2m])@:* before upgrade p50 29 MB/s, max 374 MB/s; after upgrade p50 ~4.3 TB/s, max ~28 TB/s.
 
h3. Expected
 
Repairing stats from scrub should only overwrite the fields that scrub actually computes (objects, clones, bytes, dirty/omap/pinned/whiteout/manifest/hit_set counts) and keep the cumulative I/O and recovery counters and the deep-scrub error / omap fields from the previous stats. Crimson already has a helper listing the scrub-maintained fields (@foreach_scrub_maintained_stat()@), but its @update_stats_from_scrub()@ (617a1529a31) still assigns the whole @sum@ when @stats_invalid@ is set, so it has the same problem.
 
h3. Suggested fix
 
* In all three places in @PrimaryLogScrub.cc@, copy only the scrub-maintained fields (or copy @m_scrub_cstat@ and then restore @num_rd*@, @num_wr*@, @num_*_recovered@, @num_deep_scrub_errors@, @num_large_omap_objects@, @num_omap_bytes@, @num_omap_keys@ from the old stats when the scrub is shallow).
* Optionally make the mgr delta robust against counters going backwards per PG (compute the delta per PG and ignore negative per-PG deltas), so a single PG can no longer hide cluster-wide I/O.
* Separately worth checking: why EC-optimized PGs end up with @stats_invalid@ so often in steady state (@proc_master_log()@ / ccbeb980515).
 
h3. Workaround
 
None clean. @osd_scrub_invalid_stats=false@ reduces the frequency but keeps stats invalid longer and does not fix the reset itself.

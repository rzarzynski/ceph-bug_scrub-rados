@ceph_recoverystate_perf_pg_vulnerability_duration_max_inc@ and @ceph_recoverystate_perf_pg_rebuild_duration_max_inc@ do not exist as Prometheus metrics, even though @ceph daemon osd.N perf dump@ shows a @max_inc@ field for both counters.

*Existing structure of these two counters - sample perf dump*

Output of @ceph daemon osd.N perf dump@ (or @ceph tell osd.N perf dump@ ), @recoverystate_perf@ section, after some vulnerability windows and rebuild spans have closed:

<pre>
"recoverystate_perf": {
    ...
    "pg_vulnerability_duration": {
        "avgcount": 42,
        "sum": 183.912345678,
        "max_inc": 19.204123456,
        "avgtime": 4.379341623
    },
    "pg_vulnerability_duration_min": 0.842011932,
    "pg_rebuild_duration": {
        "avgcount": 37,
        "sum": 96.558012233,
        "max_inc": 11.903411200,
        "avgtime": 2.609676006
    },
    "pg_rebuild_duration_min": 0.501233091,
    ...
}
</pre>

@pg_vulnerability_duration@/@pg_rebuild_duration@ are @LONGRUNAVG@ time counters ( @add_time_avg()@ ), so they dump as an object with @avgcount@ , @sum@ , @avgtime@ , and only when a nonzero max has been recorded @max_inc@ is dumped. @pg_vulnerability_duration_min@ / @pg_rebuild_duration_min@ are plain time gauges ( @add_time()@ ), so they dump as a bare number, not an object.

Both are updated together at every window close (src/osd/PeeringState.cc):

<pre>
perf.tinc_with_max(rs_pg_vulnerability_duration, dur);
perf.set_min_nonzero(rs_pg_vulnerability_duration_min, dur.to_nsec());
</pre>

@tinc_with_max()@ does two things to the same counter ( @rs_pg_vulnerability_duration@ ): it accumulates the usual @sum@ / @avgcount@ pair seen above for the running average, and atomically tracks the single longest @dur@ ever passed to it - that's the @max_inc@ field. There is no companion "running max" counter the way there is a @_min@ one; the max is piggy-backed inside the avg counter's own dump output.

*Root cause*

@max_inc@ is produced only by @PerfCounters::dump_formatted()@, and only on the dump path, not the schema path, and only when non-zero:



<pre><code class="cpp">
if (d->type & PERFCOUNTER_LONGRUNAVG) {
  ...
  uint64_t max_ns = std::get<2>(a);
  if (max_ns != 0) {
    f->dump_format_unquoted("max_inc", ...);   // dump only, conditional
  }
  ...
}
</code></pre>



For @PERFCOUNTER_TIME | PERFCOUNTER_LONGRUNAVG@ the schema declares exactly two fields ( @value_type: "real-integer-pair"@ → @sum@ + @avgcount@ ). There is no third schema slot for a max.

So @max_inc@ is a side value that only @perf dump@ (admin socket / @ceph tell osd.N perf dump@ ) ever shows. It is never part of the schema-shaped stats the mgr pulls from each daemon, which is exactly what the prometheus module iterates over to decide which sub-metrics ( @_sum@ , @_count@ ) to emit per @LONGRUNAVG@ counter. There is no code path in either the mgr's collector or the prometheus module that knows to look for a @max_inc@ key - it would need a schema change to add a third field to the @LONGRUNAVG@ type for this to ever be possible, and no such change exists.

*Conclusion: this is not a Prometheus exporter bug and not a naming mismatch - @max_inc@ is architecturally confined to the raw perf-dump JSON and cannot reach Prometheus (or any other mgr-side consumer) in its current form.*

*Proposed fix*

Mirror what was already done for the minimum. @pg_vulnerability_duration_min@ / @pg_rebuild_duration_min@ are standalone @add_time()@ gauges with their own schema entry and their own Prometheus metric ( @ceph_recoverystate_perf_pg_vulnerability_duration_min@ , which does work today). Add the symmetric maximum the same way instead of relying on @max_inc@ . Therefore two new counter IDs, @rs_pg_vulnerability_duration_max@ and @rs_pg_rebuild_duration_max@ , would need to be introduced in src/osd/osd_perf_counters.h.

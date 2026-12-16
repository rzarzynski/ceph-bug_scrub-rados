h2. Summary

@ceph config get <who>@ (without a specific @<key>@) scrambles option metadata (@WHO@/@section@, @MASK@, @LEVEL@, and @RO@/@can_update_at_runtime@) across options in both plain-text table output and formatted output such as @--format json@.

h2. Root Cause

In @ConfigMonitor::preprocess_command()@ (@src/mon/ConfigMonitor.cc@), @generate_entity_map()@ populates:

* @config@: @std::map<std::string, std::string, std::less<>>@ (sorted alphabetically by option name)
* @src@: @std::unordered_map<std::string, ConfigMap::ValueSource>@ (hash-table order)

The formatting loop advances iterators into both maps in lockstep:

<pre>
auto p = config.begin();
auto q = src.begin();
for (; p != config.end(); ++p, ++q) {
  ...
}
</pre>

As a result, option @p->first@ and its value @p->second@ are paired with whatever unrelated option happens to sit at bucket position @q@ in @src@.

This regression was introduced by commit @e65f676cd17836b2144fca82408412fe9e21fdaf@ ("mon/ConfigMap: use ValueSource type for generate_entity_map()"), which changed @src@ from @std::map@ to @std::unordered_map@ without updating the consumer loop.

h2. Reproduction

On a cluster (e.g. vstart) with options configured in different sections and runtime mutability:

<pre>
ceph config set global debug_osd 1/5
ceph config set osd osd_op_num_shards 8
ceph config set osd.0 osd_memory_target 2147483648
ceph config dump
ceph config get osd.0
ceph config get osd.0 --format json-pretty
</pre>

@ceph config dump@ shows the actual sources:

<pre>
WHO     MASK  LEVEL     OPTION                     VALUE        RO
global        advanced  debug_osd                  1/5
global        advanced  osd_pool_default_min_size  1
global        advanced  osd_pool_default_size      1
osd           advanced  osd_copyfrom_max_chunk     524288
osd           dev       osd_debug_misdirected_ops  true
osd           dev       osd_debug_op_order         true
osd           advanced  osd_op_num_shards          8            *
osd           advanced  osd_scrub_load_threshold   2000.000000
osd.0         basic     osd_memory_target          2147483648
</pre>

@ceph config get osd.0@ pairs values with the wrong metadata (for example, @osd_op_num_shards@ loses its @*@ / @can_update_at_runtime: false@ marker and shows @WHO=global@, while @osd_copyfrom_max_chunk@ is wrongly marked @*@ / @can_update_at_runtime: false@):

<pre>
WHO     MASK  LEVEL     OPTION                     VALUE        RO
osd           advanced  debug_osd                  1/5
osd           advanced  osd_copyfrom_max_chunk     524288       *
osd           advanced  osd_debug_misdirected_ops  true
osd.0         basic     osd_debug_op_order         true
osd           advanced  osd_memory_target          2147483648
global        advanced  osd_op_num_shards          8
global        advanced  osd_pool_default_min_size  1
osd           dev       osd_pool_default_size      1
osd           dev       osd_scrub_load_threshold   2000.000000
</pre>

h2. Expected Behavior

Each option reported by @ceph config get <who>@ (both plain-text and structured formats) should display its own @WHO@/@section@, @MASK@, @LEVEL@, and @RO@/@can_update_at_runtime@ metadata looked up by option key from @src@.

This should be categorized for mons, but I don't see a category for that.  Recategorize as you find appropriate.

https://bugzilla.redhat.com/show_bug.cgi?id=2373936


Description of problem:

1) Central config logs currently grow without bound
2) `ceph config log` by default only shows the last ten entries.  When `osd_memory_target_autoscale` is `true`, which for recent releases is default (yay!), those last ten entries almost always are `cephadm` tweaking per-host `osd_memory_target` values.
3) The default action should IMHO be to display *all* entries, with an optional numerical limit


Version-Release number of selected component (if applicable):


How reproducible:


Steps to Reproduce:
1.
2.
3.

Actual results:


Expected results:


Additional info:


1) Please add an option, say `mon_central_config_log_entries N (int)`, to treat the config log as a FIFO / ring buffer that retains only the last N entries.  The value `-1` should mean "unlimited'; the value 0 should mean "retain nothing".  The default value should be, say, 1000.

2) Add a central config option `mon_central_config_log_level` with a default value of `1` that excludes `osd_memory_target` adjustments.  Ideally we could exclude *only* adjustments made by `cephadm`, but I suspect we don't have a way to distinguish those from ones entered by an admin explicitly.  A level of `2` or `10`, say, would include everything and set the stage for any future enhancements.

Alternately, syslog-style levels like "debug", "info", or a set of tokens that can be set individually, e.g. "all:!osd_memory_target" or "!all:osd_memory_target:mon_osd_down_out_subtree_limit" a la Ansible host patterns.

3) Make the default behavior of `ceph config log` to show *all* entries, with an optional "-n|--entries" option to limit the number returned.

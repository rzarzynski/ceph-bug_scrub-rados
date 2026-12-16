Mon ConfigMonitor generate 3 *config-history* key on each 'config set' command and never delete them. With cephadm' autotune features which adjust osd_memory_target every 10 minutes, it generate too many keys on a large cluster and cause MON_DISK_BIG.

<pre><code class="shell">
# ceph config-key ls

[
"config-history/100/",
"config-history/100/+osd/host:dx-arsenalceph01rack02data-01/osd_memory_target",
"config-history/100/-osd/host:dx-arsenalceph01rack02data-01/osd_memory_target",
...
</pre>

<pre><code class="shell">
# ceph-monstore-tool mon dump-keys 2>/dev/null | awk '{print $1}' | uniq -c

     77 auth
      2 config
     12 health
    167 kv
  30593 logm
     49 mds_health
      1 mds_metadata
    696 mdsmap
    614 mgr
      1 mgr_command_descs
      3 mgr_metadata
    121 mgrstat
      1 mkfs
5932643 mon_config_key
      1 mon_sync
      8 monitor
      1 monitor_store
     18 monmap
   4498 osd_metadata
      1 osd_pg_creating
      2 osd_snap
</code></pre>

Currently we can manually delete these keys using 'config-key rm' command and change mgr/cephadm/autotune_interval to a very high value, but it should definitely to have a logic to trim the config history.

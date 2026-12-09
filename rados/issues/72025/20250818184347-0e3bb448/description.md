The teuthology job that triggered the failure is:

branch: wip-bharath9-testing-2025-07-01-2106 - contained fast EC but optimizations are off.

<pre>
2025-07-05T11:30:41.224 INFO:teuthology.orchestra.run.smithi001.stdout:
2025-07-05T11:30:41.224 INFO:teuthology.orchestra.run.smithi001.stdout: osd pool default erasure code profile = plugin=isa technique=reed_sol_van k=2 m=1 crush-failure-domain=osd
2025-07-05T11:30:41.224 INFO:teuthology.orchestra.run.smithi001.stdout:
</pre>

https://pulpito.ceph.com/skanta-2025-07-05_06:21:05-rados-wip-bharath15-testing-2025-07-04-1752-distro-default-smithi/8370905/

rados/thrash/{0-size-min-size-overrides/2-size-2-min-size 1-pg-log-overrides/normal_pg_log 2-recovery-overrides/{more-partial-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-3} backoff/normal ceph clusters/{fixed-4} crc-failures/bad_map_crc_failure d-balancer/upmap-read mon_election/classic msgr-failures/osd-delay msgr/async-v1only objectstore/{bluestore/{alloc$/{hybrid} base mem$/{normal-2} onode-segment$/{512K} write$/{v1/{compr$/{yes$/{zlib}} v1}}}} rados supported-random-distro$/{ubuntu_latest} thrashers/pggrow_host thrashosds-health workloads/radosbench}

<pre>
2025-07-05T12:03:08.171 INFO:tasks.ceph.ceph_manager.ceph:no progress seen, keeping timeout for now
2025-07-05T12:03:12.305 INFO:tasks.ceph.ceph_manager.ceph:no progress seen, keeping timeout for now
2025-07-05T12:03:16.526 INFO:tasks.ceph.ceph_manager.ceph:no progress seen, keeping timeout for now
2025-07-05T12:03:16.852 INFO:tasks.ceph.ceph_manager.ceph:dumping pgs not recovered yet
2025-07-05T12:03:17.294 INFO:tasks.ceph.ceph_manager.ceph:PG 6.5 is not active+clean
2025-07-05T12:03:17.294 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '6.5', 'version': "0'0", 'reported_seq': 1281, 'reported_epoch': 1128, 'state': 'undersized+peered', 'last_fresh': '2025-07-05T12:03:14.098590+0000', 'last_change': '2025-07-05T11:43:07.175250+0000', 'last_active': '2025-07-05T11:42:49.022715+0000', 'last_peered': '2025-07-05T12:03:14.098590+0000', 'last_clean': '2025-07-05T11:42:49.022715+0000', 'last_became_active': '0.000000', 'last_became_peered': '2025-07-05T11:43:07.175250+0000', 'last_unstale': '2025-07-05T12:03:14.098590+0000', 'last_undegraded': '2025-07-05T12:03:14.098590+0000', 'last_fullsized': '2025-07-05T11:43:07.172338+0000', 'mapping_epoch': 489, 'log_start': "0'0", 'ondisk_log_start': "0'0", 'created': 489, 'last_epoch_clean': 0, 'parent': '0.0', 'parent_split_bits': 0, 'last_scrub': "0'0", 'last_scrub_stamp': '2025-07-05T11:42:49.022715+0000', 'last_deep_scrub': "0'0", 'last_deep_scrub_stamp': '2025-07-05T11:42:49.022715+0000', 'last_clean_scrub_stamp': '2025-07-05T11:42:49.022715+0000', 'objects_scrubbed': 0, 'log_size': 0, 'log_dups_size': 0, 'ondisk_log_size': 0, 'stats_invalid': True, 'dirty_stats_invalid': False, 'omap_stats_invalid': False, 'hitset_stats_invalid': False, 'hitset_bytes_stats_invalid': False, 'pin_stats_invalid': False, 'manifest_stats_invalid': False, 'snaptrimq_len': 0, 'last_scrub_duration': 0, 'scrub_schedule': 'queued for scrub', 'scrub_duration': 0, 'objects_trimmed': 0, 'snaptrim_duration': 0, 'stat_sum': {'num_bytes': 0, 'num_objects': 0, 'num_object_clones': 0, 'num_object_copies': 0, 'num_objects_missing_on_primary': 0, 'num_objects_missing': 0, 'num_objects_degraded': 0, 'num_objects_misplaced': 0, 'num_objects_unfound': 0, 'num_objects_dirty': 0, 'num_whiteouts': 0, 'num_read': 0, 'num_read_kb': 0, 'num_write': 0, 'num_write_kb': 0, 'num_scrub_errors': 0, 'num_shallow_scrub_errors': 0, 'num_deep_scrub_errors': 0, 'num_objects_recovered': 0, 'num_bytes_recovered': 0, 'num_keys_recovered': 0, 'num_objects_omap': 0, 'num_objects_hit_set_archive': 0, 'num_bytes_hit_set_archive': 0, 'num_flush': 0, 'num_flush_kb': 0, 'num_evict': 0, 'num_evict_kb': 0, 'num_promote': 0, 'num_flush_mode_high': 0, 'num_flush_mode_low': 0, 'num_evict_mode_some': 0, 'num_evict_mode_full': 0, 'num_objects_pinned': 0, 'num_legacy_snapsets': 0, 'num_large_omap_objects': 0, 'num_objects_manifest': 0, 'num_omap_bytes': 0, 'num_omap_keys': 0, 'num_objects_repaired': 0}, 'up': [2], 'acting': [2], 'avail_no_missing': ['2'], 'object_location_counts': [], 'blocked_by': [], 'up_primary': 2, 'acting_primary': 2, 'purged_snaps': []}
</pre>

<pre>
2025-07-05T12:03:27.323 INFO:teuthology.orchestra.run.smithi001.stderr:nodeep-scrub is unset
2025-07-05T12:03:27.349 INFO:tasks.daemonwatchdog.daemon_watchdog:BARK! unmounting mounts and killing all daemons
2025-07-05T12:03:27.551 INFO:tasks.ceph.osd.5.smithi030.stderr:2025-07-05T12:03:27.547+0000 7fa1e1eaf640 -1 osd.5 1134 handle_osd_map injecting map crc failure
2025-07-05T12:03:27.551 INFO:tasks.ceph.osd.11.smithi191.stderr:2025-07-05T12:03:27.542+0000 7fb893973640 -1 osd.11 1134 handle_osd_map injecting map crc failure
2025-07-05T12:03:28.319 INFO:tasks.radosbench.radosbench.0.smithi191.stdout: 1237      16       621       605 0.0305636         0           -      0.2732
2025-07-05T12:03:29.319 INFO:tasks.radosbench.radosbench.0.smithi191.stdout: 1238      16       621       605 0.0305389         0           -      0.2732
2025-07-05T12:03:29.335 INFO:tasks.ceph.osd.1.smithi030.stderr:2025-07-05T12:03:29.331+0000 7fed3c54f640 -1 osd.1 1137 handle_osd_map injecting map crc failure
2025-07-05T12:03:29.466 INFO:tasks.ceph.osd.0:Sent signal 15
2025-07-05T12:03:29.467 INFO:tasks.ceph.osd.4:Sent signal 15
2025-07-05T12:03:29.467 INFO:tasks.ceph.osd.8:Sent signal 15
2025-07-05T12:03:29.467 INFO:tasks.ceph.osd.12:Sent signal 15
2025-07-05T12:03:29.467 INFO:tasks.ceph.osd.1:Sent signal 15
</pre>

Watchdog barked 30 minutes earlier which was triggered by the cluster logging the inactive PG.

The thrasher after killing the OSD hadn't made progress with the PG for 30min, so the watchdog barked.

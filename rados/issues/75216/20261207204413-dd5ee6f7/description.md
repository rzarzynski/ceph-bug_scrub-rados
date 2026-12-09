/a/nmordech-2026-02-25_11:36:23-rados-wip-rocky10-branch-of-the-day-2026-02-24-1771941190-distro-default-trial/70155
<pre>
2026-02-25T14:43:16.746 INFO:tasks.ceph.ceph_manager.ceph:PG 3.31 is not active+clean
2026-02-25T14:43:16.746 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '3.31', 'version': "420'144", 'reported_seq': 3380, 'reported_epoch': 1788, 'state': 'active+recovery_wait+undersized+degraded+remapped', 'last_fresh': '2026-02-25T14:43:13.103813+0000', 'last_change': '2026-02-25T14:13:16.171412+0000', 'last_active': '2026-02-25T14:43:13.103813+0000', 'last_peered': '2026-02-25T14:43:13.103813+0000', 'last_clean': '2026-02-25T13:50:30.538012+0000', 'last_became_active': '2026-02-25T14:12:04.153172+0000', 'last_became_peered': '2026-02-25T14:12:04.153172+0000', 'last_unstale': '2026-02-25T14:43:13.103813+0000', 'last_undegraded': '2026-02-25T14:06:20.703942+0000', 'last_fullsized': '2026-02-25T14:06:20.600267+0000', 'mapping_epoch': 794, 'log_start': "0'0", 'ondisk_log_start': "0'0", 'created': 731, 'last_epoch_clean': 164, 'parent': '0.0', 'parent_split_bits': 6, 'last_scrub': "0'0", 'last_scrub_stamp': '2026-02-25T13:41:17.661725+0000', 'last_deep_scrub': "0'0", 'last_deep_scrub_stamp': '2026-02-25T13:41:17.661725+0000', 'last_clean_scrub_stamp': '2026-02-25T13:41:17.661725+0000', 'objects_scrubbed': 0, 'log_size': 144, 'log_dups_size': 0, 'ondisk_log_size': 144, 'stats_invalid': True, 'dirty_stats_invalid': False, 'omap_stats_invalid': False, 'hitset_stats_invalid': False, 'hitset_bytes_stats_invalid': False, 'pin_stats_invalid': False, 'manifest_stats_invalid': False, 'snaptrimq_len': 3, 'last_scrub_duration': 0, 'scrub_schedule': 'no scrub is scheduled', 'scrub_duration': 0, 'objects_trimmed': 0, 'snaptrim_duration': 0, 'stat_sum': {'num_bytes': 9557334, 'num_objects': 3, 'num_object_clones': 3, 'num_object_copies': 42, 'num_objects_missing_on_primary': 0, 'num_objects_missing': 0, 'num_objects_degraded': 68, 'num_objects_misplaced': 21, 'num_objects_unfound': 0, 'num_objects_dirty': 3, 'num_whiteouts': 0, 'num_read': 11, 'num_read_kb': 25804, 'num_write': 40, 'num_write_kb': 10054, 'num_scrub_errors': 0, 'num_shallow_scrub_errors': 0, 'num_deep_scrub_errors': 0, 'num_objects_recovered': 1, 'num_bytes_recovered': 409600, 'num_keys_recovered': 0, 'num_objects_omap': 0, 'num_objects_hit_set_archive': 0, 'num_bytes_hit_set_archive': 0, 'num_flush': 0, 'num_flush_kb': 0, 'num_evict': 0, 'num_evict_kb': 0, 'num_promote': 0, 'num_flush_mode_high': 0, 'num_flush_mode_low': 0, 'num_evict_mode_some': 0, 'num_evict_mode_full': 0, 'num_objects_pinned': 0, 'num_legacy_snapsets': 0, 'num_large_omap_objects': 0, 'num_objects_manifest': 0, 'num_omap_bytes': 0, 'num_omap_keys': 0, 'num_objects_repaired': 0}, 'up': [10, 2147483647, 3, 4, 2147483647, 2147483647, 2147483647, 2, 6, 2147483647, 14, 2147483647, 2147483647, 2147483647], 'acting': [2147483647, 4, 2147483647, 2147483647, 10, 1, 13, 2, 2147483647, 6, 14, 2, 1, 8], 'avail_no_missing': ['14(10)', '1(5)', '1(12)', '2(2)', '2(11)', '4(1)', '5(0)', '6(3)', '8(13)', '9(9)', '10(4)', '13(6)', '13(8)', '14(7)'], 'object_location_counts': [{'shards': '1(5),1(12),2(2),2(11),4(1),5(0),6(3),8(13),9(9),10(4),13(6),13(8),14(7),14(10)', 'objects': 6}, {'shards': '1(5),1(12),2(7),2(11),4(1),6(9),8(13),10(4),13(6),14(10)', 'objects': -3}], 'blocked_by': [], 'up_primary': 10, 'acting_primary': 14, 'purged_snaps': [{'start': '2', 'length': '5e'}, {'start': '61', 'length': '2'}, {'start': '65', 'length': '6'}, {'start': '6c', 'length': '2'}, {'start': '70', 'length': '5'}, {'start': '77', 'length': '1'}, {'start': '7b', 'length': '2'}, {'start': '7f', 'length': '1'}]}
2026-02-25T14:43:16.749 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_ceph-c_506b402a3d3a240d0bfe073b4769eaffdf84497b/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_ceph-c_506b402a3d3a240d0bfe073b4769eaffdf84497b/qa/tasks/ceph_manager.py", line 1505, in _do_thrash
    self.ceph_manager.wait_for_recovery(
  File "/home/teuthworker/src/git.ceph.com_ceph-c_506b402a3d3a240d0bfe073b4769eaffdf84497b/qa/tasks/ceph_manager.py", line 3032, in wait_for_recovery
    assert now - start < timeout, \
           ^^^^^^^^^^^^^^^^^^^^^
AssertionError: wait_for_recovery: failed before timeout expired

...

description: rados/thrash-erasure-code-isa/{arch/x86_64 ceph clusters/{fixed-4} ec_optimizations/ec_optimizations_on
  mon_election/connectivity msgr-failures/osd-dispatch-delay objectstore/{bluestore/{alloc$/{hybrid}
  base mem$/{normal-1} onode-segment$/{none} write$/{v2/{compr$/{yes$/{zlib}} v2}}}}
  rados recovery-overrides/{default} supported-random-distro$/{rpm_latest} thrashers/pggrow_host
  thrashosds-health workloads/ec-rados-plugin=isa-k=10-m=4}
duration: 4814.028774261475
failure_reason: 'The WatchDog barked due to Thrasher OSDThrasher threw exception wait_for_recovery:
  failed before timeout expired'
</pre>

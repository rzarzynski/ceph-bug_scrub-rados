/a/yuriw-2023-02-24_17:50:19-rados-main-distro-default-smithi/7186711
<pre><code class="text">
2023-02-25T00:20:03.741 INFO:tasks.ceph.ceph_manager.ceph:PG 3.15 is not active+clean
2023-02-25T00:20:03.741 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '3.15', 'version': "831'2798", 'reported_seq': 6832, 'reported_epoch': 1624, 'state': 'active+clean+scrubbing', 'last_fresh': '2023-02-25T00:19:54.855315+0000', 'last_change': '2023-02-24T23:51:09.118454+0000', 'last_active': '2023-02-25T00:19:54.855315+0000', 'last_peered': '2023-02-25T00:19:54.855315+0000', 'last_clean': '2023-02-25T00:19:54.855315+0000', 'last_became_active': '2023-02-24T23:48:11.272128+0000', 'last_became_peered': '2023-02-24T23:48:11.272128+0000', 'last_unstale': '2023-02-25T00:19:54.855315+0000', 'last_undegraded': '2023-02-25T00:19:54.855315+0000', 'last_fullsized': '2023-02-25T00:19:54.855315+0000', 'mapping_epoch': 690, 'log_start': "0'0", 'ondisk_log_start': "0'0", 'created': 666, 'last_epoch_clean': 691, 'parent': '0.0', 'parent_split_bits': 5, 'last_scrub': "747'2570", 'last_scrub_stamp': '2023-02-24T23:49:08.414582+0000', 'last_deep_scrub': "0'0", 'last_deep_scrub_stamp': '2023-02-24T23:36:38.882905+0000', 'last_clean_scrub_stamp': '2023-02-24T23:49:08.414582+0000', 'objects_scrubbed': 0, 'log_size': 2798, 'log_dups_size': 0, 'ondisk_log_size': 2798, 'stats_invalid': False, 'dirty_stats_invalid': False, 'omap_stats_invalid': False, 'hitset_stats_invalid': False, 'hitset_bytes_stats_invalid': False, 'pin_stats_invalid': False, 'manifest_stats_invalid': False, 'snaptrimq_len': 0, 'last_scrub_duration': 1, 'scrub_schedule': 'scrubbing for 1726s', 'scrub_duration': 0.608960773, 'objects_trimmed': 0, 'snaptrim_duration': 0.581131349, 'stat_sum': {'num_bytes': 61734912, 'num_objects': 19, 'num_object_clones': 14, 'num_object_copies': 57, 'num_objects_missing_on_primary': 0, 'num_objects_missing': 0, 'num_objects_degraded': 0, 'num_objects_misplaced': 0, 'num_objects_unfound': 0, 'num_objects_dirty': 19, 'num_whiteouts': 0, 'num_read': 36, 'num_read_kb': 107729, 'num_write': 90, 'num_write_kb': 32280, 'num_scrub_errors': 0, 'num_shallow_scrub_errors': 0, 'num_deep_scrub_errors': 0, 'num_objects_recovered': 0, 'num_bytes_recovered': 0, 'num_keys_recovered': 0, 'num_objects_omap': 0, 'num_objects_hit_set_archive': 0, 'num_bytes_hit_set_archive': 0, 'num_flush': 0, 'num_flush_kb': 0, 'num_evict': 0, 'num_evict_kb': 0, 'num_promote': 0, 'num_flush_mode_high': 0, 'num_flush_mode_low': 0, 'num_evict_mode_some': 0, 'num_evict_mode_full': 0, 'num_objects_pinned': 0, 'num_legacy_snapsets': 0, 'num_large_omap_objects': 0, 'num_objects_manifest': 0, 'num_omap_bytes': 0, 'num_omap_keys': 0, 'num_objects_repaired': 0}, 'up': [7, 3, 6], 'acting': [7, 3, 6], 'avail_no_missing': [], 'object_location_counts': [], 'blocked_by': [], 'up_primary': 7, 'acting_primary': 7, 'purged_snaps': [{'start': '247', 'length': '1'}, {'start': '254', 'length': '1'}, {'start': '25f', 'length': '1'}, {'start': '262', 'length': '1'}, {'start': '269', 'length': '2'}, {'start': '26f', 'length': '1'}, {'start': '27d', 'length': '1'}, {'start': '280', 'length': '1'}, {'start': '283', 'length': '1'}, {'start': '28e', 'length': '2'}, {'start': '297', 'length': '2'}, {'start': '29d', 'length': '1'}, {'start': '2a1', 'length': '2'}, {'start': '2a4', 'length': '2'}, {'start': '2ab', 'length': '2'}, {'start': '2b0', 'length': '3'}, {'start': '2b4', 'length': '1'}, {'start': '2b7', 'length': '1'}, {'start': '2bc', 'length': '1'}, {'start': '2be', 'length': '1'}, {'start': '2c1', 'length': '2'}, {'start': '2cd', 'length': '1'}]}
2023-02-25T00:20:03.742 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f9d812a56231a14fafcdfb339f87d3d9a9e6e55f/qa/tasks/ceph_manager.py", line 190, in wrapper
    return func(self)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f9d812a56231a14fafcdfb339f87d3d9a9e6e55f/qa/tasks/ceph_manager.py", line 1391, in _do_thrash
    self.test_map_discontinuity()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f9d812a56231a14fafcdfb339f87d3d9a9e6e55f/qa/tasks/ceph_manager.py", line 1175, in test_map_discontinuity
    self.ceph_manager.wait_for_clean(
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f9d812a56231a14fafcdfb339f87d3d9a9e6e55f/qa/tasks/ceph_manager.py", line 2747, in wait_for_clean
    assert time.time() - start < timeout, \
AssertionError: wait_for_clean: failed before timeout expired
</code></pre>

Last pg map before Traceback:
<pre><code class="text">
{
  "pgs_by_state": [
    {
      "state_name": "active+clean",
      "count": 43
    },
    {
      "state_name": "down+remapped",
      "count": 1
    },
    {
      "state_name": "active+clean+scrubbing",
      "count": 1
    }
  ],
  "num_pgs": 45,
  "num_pools": 3,
  "num_objects": 191,
  "data_bytes": 465383968,
  "bytes_used": 2945564672,
  "bytes_avail": 673511784448,
  "bytes_total": 676457349120,
  "inactive_pgs_ratio": 0.02222222276031971
}
</code></pre>

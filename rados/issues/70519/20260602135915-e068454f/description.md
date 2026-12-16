/a/yuriw-2025-03-11_17:59:57-rados-wip-yuri11-testing-2025-03-11-0848-reef-distro-default-smithi/8181524
<pre>
2025-03-11T21:09:14.358 INFO:tasks.thrashosds.thrasher:Choosing PG 1.a with acting set [1, 2147483647, 2, 0, 5, 4]
2025-03-11T21:09:14.358 INFO:tasks.thrashosds.thrasher:Killing osd 1, live_osds are [5, 7, 4, 0, 3, 1, 6, 2]
...
2025-03-11T21:09:31.924 INFO:tasks.thrashosds.thrasher:Killing osd 2147483647, live_osds are [5, 7, 4, 0, 3, 6, 2]
...
2025-03-11T21:09:17.302 INFO:tasks.ceph.ceph_manager.ceph:PG 1.a is not active+clean
2025-03-11T21:09:17.303 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '1.a', 'version': "905'2224", 'reported_seq': 3035, 'reported_epoch': 938, 'state': 'stale+active+undersized+remapped', 'last_fresh': '2025-03-11T21:09:10.557119+0000', 'last_change': '2025-03-11T21:09:10.557567+0000', 'last_active': '2025-03-11T21:09:10.557119+0000', 'last_peered': '2025-03-11T21:09:10.557119+0000', 'last_clean': '2025-03-11T21:08:40.779671+0000', 'last_became_active': '2025-03-11T21:08:45.878157+0000', 'last_became_peered': '2025-03-11T21:08:45.878157+0000', 'last_unstale': '2025-03-11T21:09:14.936013+0000', 'last_undegraded': '2025-03-11T21:09:10.557119+0000', 'last_fullsized': '2025-03-11T21:08:45.682291+0000', 'mapping_epoch': 915, 'log_start': "0'0", 'ondisk_log_start': "0'0", 'created': 19, 'last_epoch_clean': 887, 'parent': '0.0', 'parent_split_bits': 0, 'last_scrub': "771'1878", 'last_scrub_stamp': '2025-03-11T21:06:19.835528+0000', 'last_deep_scrub': "0'0", 'last_deep_scrub_stamp': '2025-03-11T20:53:39.749099+0000', 'last_clean_scrub_stamp': '2025-03-11T21:06:19.835528+0000', 'objects_scrubbed': 44, 'log_size': 2224, 'log_dups_size': 0, 'ondisk_log_size': 2224, 'stats_invalid': False, 'dirty_stats_invalid': False, 'omap_stats_invalid': False, 'hitset_stats_invalid': False, 'hitset_bytes_stats_invalid': False, 'pin_stats_invalid': False, 'manifest_stats_invalid': False, 'snaptrimq_len': 0, 'last_scrub_duration': 1, 'scrub_schedule': 'queued for scrub', 'scrub_duration': 0.031644763, 'objects_trimmed': 0, 'snaptrim_duration': 0.035564756, 'stat_sum': {'num_bytes': 154025984, 'num_objects': 62, 'num_object_clones': 57, 'num_object_copies': 372, 'num_objects_missing_on_primary': 0, 'num_objects_missing': 0, 'num_objects_degraded': 0, 'num_objects_misplaced': 0, 'num_objects_unfound': 0, 'num_objects_dirty': 62, 'num_whiteouts': 1, 'num_read': 404, 'num_read_kb': 472424, 'num_write': 810, 'num_write_kb': 191248, 'num_scrub_errors': 0, 'num_shallow_scrub_errors': 0, 'num_deep_scrub_errors': 0, 'num_objects_recovered': 1794, 'num_bytes_recovered': 2369486848, 'num_keys_recovered': 0, 'num_objects_omap': 0, 'num_objects_hit_set_archive': 0, 'num_bytes_hit_set_archive': 0, 'num_flush': 0, 'num_flush_kb': 0, 'num_evict': 0, 'num_evict_kb': 0, 'num_promote': 0, 'num_flush_mode_high': 0, 'num_flush_mode_low': 0, 'num_evict_mode_some': 0, 'num_evict_mode_full': 0, 'num_objects_pinned': 0, 'num_legacy_snapsets': 0, 'num_large_omap_objects': 0, 'num_objects_manifest': 0, 'num_omap_bytes': 0, 'num_omap_keys': 0, 'num_objects_repaired': 0}, 'up': [1, 6, 2, 0, 5, 4], 'acting': [1, 2147483647, 2, 0, 5, 4], 'avail_no_missing': ['1(0)', '0(3)', '2(2)', '3(4)', '4(1)', '4(5)', '5(2)', '5(4)', '6(1)', '7(5)'], 'object_location_counts': [{'shards': '0(3),1(0),2(2),4(5),5(4)', 'objects': 62}], 'blocked_by': [], 'up_primary': 1, 'acting_primary': 1, 'purged_snaps': []}
...
2025-03-11T21:09:31.924 INFO:tasks.thrashosds.thrasher:Killing osd 2147483647, live_osds are [5, 7, 4, 0, 3, 6, 2]
2025-03-11T21:09:31.925 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_8f18c59bceb0c5386aced50799ca7d9a045d5ebd/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_8f18c59bceb0c5386aced50799ca7d9a045d5ebd/qa/tasks/ceph_manager.py", line 1439, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_8f18c59bceb0c5386aced50799ca7d9a045d5ebd/qa/tasks/ceph_manager.py", line 991, in test_pool_min_size
    self.kill_osd(osd=acting_set[i], mark_out=True)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_8f18c59bceb0c5386aced50799ca7d9a045d5ebd/qa/tasks/ceph_manager.py", line 349, in kill_osd
    self.live_osds.remove(osd)
ValueError: list.remove(x): x not in list
</pre>

The aim of the test above is to selectively push PGs to their min_size and test that recovery still occurs. It does this by randomly picking a PG and failing the OSDs according to the PG's acting set.

Before the thrasher starts, it asserts that all pgs are recovered and active+clean:
https://github.com/ceph/ceph/blob/f5f9af4ff4f4238f0af2c3572ac46fcf94d3de82/qa/tasks/ceph_manager.py#L1006-L1012
<pre>
        self.ceph_manager.wait_for_recovery(
            timeout=self.config.get('timeout')
            )
        self.log("doing min_size thrashing")
        self.ceph_manager.wait_for_clean(timeout=180)
        assert self.ceph_manager.is_clean(), \
            'not clean before minsize thrashing starts'
</pre>

A bit later on, the test selects a pg and retrieves its acting set:
https://github.com/ceph/ceph/blob/f5f9af4ff4f4238f0af2c3572ac46fcf94d3de82/qa/tasks/ceph_manager.py#L1041
<pre>
                acting_set = self.get_rand_pg_acting_set(pool_id)
</pre>

However, there is a chance that a pg is active+clean at the assertion, but gets remapped when we later go to collect the pg. In this case, the pg the test chose was not active+clean even though it likely was at the time of the assert. In this case, it led to the thrasher choosing a placeholder OSD, which sometimes looks like "NONE", and other times like "2147483647". This placeholder appears during a remap stage since in EC pools, order must be maintained in the acting set unlike replicated pools, where the acting set would shrink by one.

The last mention of pg 1.a I could find on the primary osd.1 was here, where it was listed as "active+clean":
<pre>
2025-03-11T21:09:13.931+0000 7f9dcc433640 10 osd.1 pg_epoch: 941 pg[1.as0( v 905'2224 (0'0,905'2224] local-lis/les=939/940 n=62 ec=19/19 lis/c=939/939 les/c/f=940/940/0 sis=939) [1,6,2,0,5,4]p1(0) r=0 lpr=939 crt=905'2224 lcod 905'2222 mlcod 0'0 active+clean] do_peering_event: epoch_sent: 941 epoch_requested: 941 NullEvt
</pre>

So the test seems to have chosen it at an inopportune time. Like the test tries to ensure with its current assert placement, the pg should be active+clean when we choose it. Perhaps we can rearrange the assertion so that happens closer to when the pg is actually selected, then check that the acting set does not contain placeholders.

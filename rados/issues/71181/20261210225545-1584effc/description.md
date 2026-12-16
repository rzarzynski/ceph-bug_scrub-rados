/a/yuriw-2025-05-01_16:01:40-rados-reef-release-distro-default-smithi/8267604
<pre>
2025-05-01T18:14:06.430 DEBUG:tasks.ec_inconsistent_hinfo:pg={'pgid': '2.0', 'version': "23'28444", 'reported_seq': 85428, 'reported_epoch': 32, 'state': 'peering', 'last_fresh': '2025-05-01T18:14:02.169245+0000', 'last_change': '2025-05-01T18:14:02.169419+0000', 'last_active': '2025-05-01T18:14:02.169245+0000', 'last_peered': '2025-05-01T18:14:01.712859+0000', 'last_clean': '2025-05-01T18:14:01.712859+0000', 'last_became_active': '2025-05-01T18:12:45.115953+0000', 'last_became_peered': '2025-05-01T18:12:45.115953+0000', 'last_unstale': '2025-05-01T18:14:02.169245+0000', 'last_undegraded': '2025-05-01T18:14:02.169245+0000', 'last_fullsized': '2025-05-01T18:14:02.169245+0000', 'mapping_epoch': 32, 'log_start': "23'28377", 'ondisk_log_start': "23'28377", 'created': 15, 'last_epoch_clean': 31, 'parent': '0.0', 'parent_split_bits': 0, 'last_scrub': "18'2", 'last_scrub_stamp': '2025-05-01T18:11:45.638151+0000', 'last_deep_scrub': "18'2", 'last_deep_scrub_stamp': '2025-05-01T18:11:45.638151+0000', 'last_clean_scrub_stamp': '2025-05-01T18:11:45.638151+0000', 'objects_scrubbed': 2, 'log_size': 67, 'log_dups_size': 3000, 'ondisk_log_size': 67, 'stats_invalid': False, 'dirty_stats_invalid': False, 'omap_stats_invalid': False, 'hitset_stats_invalid': False, 'hitset_bytes_stats_invalid': False, 'pin_stats_invalid': False, 'manifest_stats_invalid': False, 'snaptrimq_len': 0, 'last_scrub_duration': 1, 'scrub_schedule': 'periodic scrub scheduled @ 2025-05-03T00:54:37.688524+0000', 'scrub_duration': 0.001890318, 'objects_trimmed': 0, 'snaptrim_duration': 0, 'stat_sum': {'num_bytes': 233003972, 'num_objects': 28444, 'num_object_clones': 0, 'num_object_copies': 85332, 'num_objects_missing_on_primary': 0, 'num_objects_missing': 0, 'num_objects_degraded': 0, 'num_objects_misplaced': 0, 'num_objects_unfound': 0, 'num_objects_dirty': 28444, 'num_whiteouts': 0, 'num_read': 0, 'num_read_kb': 0, 'num_write': 28444, 'num_write_kb': 227545, 'num_scrub_errors': 0, 'num_shallow_scrub_errors': 0, 'num_deep_scrub_errors': 0, 'num_objects_recovered': 28445, 'num_bytes_recovered': 233011610, 'num_keys_recovered': 0, 'num_objects_omap': 0, 'num_objects_hit_set_archive': 0, 'num_bytes_hit_set_archive': 0, 'num_flush': 0, 'num_flush_kb': 0, 'num_evict': 0, 'num_evict_kb': 0, 'num_promote': 0, 'num_flush_mode_high': 0, 'num_flush_mode_low': 0, 'num_evict_mode_some': 0, 'num_evict_mode_full': 0, 'num_objects_pinned': 0, 'num_legacy_snapsets': 0, 'num_large_omap_objects': 0, 'num_objects_manifest': 0, 'num_omap_bytes': 0, 'num_omap_keys': 0, 'num_objects_repaired': 1}, 'up': [3, 0, 2], 'acting': [3, 0, 2], 'avail_no_missing': [], 'object_location_counts': [], 'blocked_by': [0, 1, 2], 'up_primary': 3, 'acting_primary': 3, 'purged_snaps': []}
2025-05-01T18:14:06.431 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_dc15ac4a651ab5968cb4ffaa9ef0ff1a02484ea2/teuthology/run_tasks.py", line 105, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_teuthology_dc15ac4a651ab5968cb4ffaa9ef0ff1a02484ea2/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_77486958ab0589bbbb8ea5260a9b7df0802a0136/qa/tasks/ec_inconsistent_hinfo.py", line 159, in task
    assert 'clean' in pg['state'].split('+')
AssertionError
</pre>

The "ec_inconsistent_hinfo" test is meant to test the handling of objects with inconsistent hash info during backfill and deep-scrub. The failure happened on this line: https://github.com/ceph/ceph/blob/77486958ab0589bbbb8ea5260a9b7df0802a0136/qa/tasks/ec_inconsistent_hinfo.py#L159

In the test, pg 2.0 is chosen from an EC pool. A test object is created, and we remove the test object's hash info from a non-primary OSD's shard in pg 2.0's acting set. Then, pg 2.0 is instructed to deep-scrub and repair. Then, we remove the test object's hash info from the primary OSD's shard in pg 2.0's acting set, then mark that OSD out to trigger rebalance/backfill.

After we wait for backfill to complete and for the pg to become clean, we collect stats for pg 2.0 and assert that "clean" is part of the pg's status.

This is where the test fails. Although we waited for the pg to become clean, pg 2.0 is peering when we collected its stats. Looking at the time stamps below, the pg may have been "active+clean+remapped" when we checked it for cleanliness initially, but then it had quickly shifted into "peering" state by the time we collected the stats. IIUC, "peering" makes sense after the pg is "remapped" since the OSDs need to all agree on the objects in the pg before moving to "active+clean".

Pg 2.0's reported epoch was 32 when the stats were collected. Here is a snippet of pg 2.0's state at that epoch from the primary, osd.3. Here, that the pg started out as "active+clean+remapped".
<pre>
2025-05-01T18:14:02.167+0000 7f04b77c4640 10 osd.3 pg_epoch: 31 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=30/31 n=28444 ec=15/15 lis/c=30/30 les/c/f=31/31/0 sis=30) [3,0,2]/[3,1,2]p3(0) r=0 lpr=30 crt=23'28444 mlcod 0'0 active+clean+remapped] handle_advance_map [3,0,2]/[3,0,2] -- 3/3
2025-05-01T18:14:02.167+0000 7f04b77c4640 20 osd.3 pg_epoch: 32 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=30/31 n=28444 ec=15/15 lis/c=30/30 les/c/f=31/31/0 sis=30) [3,0,2]/[3,1,2]p3(0) r=0 lpr=30 crt=23'28444 mlcod 0'0 active+clean+remapped] new interval newup [3,0,2] newacting [3,0,2]
</pre>

Then, pg 2.0 goes from "active+clean+remapped" --> "active+remapped" --> "active" --> "unknown" --> "peering", all while still in epoch 32, AND all in the span of only 1 ms:
<pre>
2025-05-01T18:14:02.167+0000 7f04b77c4640  5 osd.3 pg_epoch: 32 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=30/31 n=28444 ec=15/15 lis/c=30/30 les/c/f=31/31/0 sis=30) [3,0,2]/[3,1,2]p3(0) r=0 lpr=30 crt=23'28444 mlcod 0'0 active+remapped mbc={0={},1={},2={}}] exit Started/Primary/Active 77.273592 0 0.000000
...
2025-05-01T18:14:02.167+0000 7f04b77c4640 10 osd.3 pg_epoch: 32 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=30/31 n=28444 ec=15/15 lis/c=30/30 les/c/f=31/31/0 sis=30) [3,0,2]p3(0) r=0 lpr=32 pi=[30,32)/1 crt=23'28444 mlcod 0'0 active mbc={0={},1={},2={}}] start_peering_interval: check_new_interval output: check_new_interval interval(30-31 up [3,0,2](3) acting [3,1,2](3)) up_thru 30 up_from 27 last_epoch_clean 31 interval(30-31 up [3,0,2](3) acting [3,1,2](3) maybe_went_rw) : primary up 27-30 includes interval
...
2025-05-01T18:14:02.167+0000 7f04b77c4640 10 osd.3 pg_epoch: 32 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=30/31 n=28444 ec=15/15 lis/c=30/30 les/c/f=31/31/0 sis=32 pruub=10.954117775s) [3,0,2]p3(0) r=0 lpr=32 pi=[30,32)/1 crt=23'28444 mlcod 0'0 unknown pruub 97.262329102s@ mbc={0={},1={},2={}}] clear_primary_state
...
2025-05-01T18:14:02.168+0000 7f04b77c4640  5 osd.3 pg_epoch: 32 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=30/31 n=28444 ec=15/15 lis/c=30/30 les/c/f=31/31/0 sis=32 pruub=10.954117775s) [3,0,2]p3(0) r=0 lpr=32 pi=[30,32)/1 crt=23'28444 mlcod 0'0 peering pruub 97.262329102s@ mbc={}] enter Started/Primary/Peering/GetInfo
</pre>

After it gets out of "peering", it goes through a few more transition states before entering "active+clean":
<pre>
2025-05-01T18:14:03.180+0000 7f04b77c4640 10 osd.3 pg_epoch: 33 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=32/33 n=28444 ec=15/15 lis/c=32/32 les/c/f=33/33/0 sis=32) [3,0,2]p3(0) r=0 lpr=32 crt=23'28444 mlcod 0'0 active+clean] share_pg_info
</pre>

By the end of osd.3's log, the pg is "active+clean":
<pre>
2025-05-01T18:14:51.886+0000 7f04c73eb640 20 osd.3 pg_epoch: 33 pg[2.0s0( v 23'28444 (23'28377,23'28444] local-lis/les=32/33 n=28444 ec=15/15 lis/c=32/32 les/c/f=33/33/0 sis=32) [3,0,2]p3(0) r=0 lpr=32 crt=23'28444 mlcod 0'0 active+clean] scrubber<NotActive>: update_scrub_stats: period: 15s/120s-> 120s last:2025-05-01T18:14:21
</pre>

This test did pass in a rerun: https://pulpito.ceph.com/yuriw-2025-05-01_21:33:54-rados-reef-release-distro-default-smithi/8268600/

So, I suspect this failure is a timing issue.

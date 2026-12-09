Seen in 1 job of lflores-2026-11-10_03:03:20-rados-wip-lflores-testing-3-2026-11-09-2115-distro-default-gibba:
* https://pulpito.ceph.com/lflores-2026-11-10_03:03:20-rados-wip-lflores-testing-3-2026-11-09-2115-distro-default-gibba/738457/

Failure: reached maximum tries (800) after waiting for 4800 seconds

h3. Note: The analysis below should be human-verified!!!

What the analysis found (via the qa_triage tool):

The job runs radosbench on an erasure-coded pool (isa k=2 m=1) while the minsize_recovery thrasher kills OSDs. The thrasher itself failed early with an AssertionError in its min-size test, and the daemon watchdog then stopped the cluster. Earlier on in the health, slow ops were reported, which may be part of the root cause.

<pre>
2026-11-10T07:05:30.860 INFO:teuthology.orchestra.run.gibba002.stdout:{"fsid":"34c119f4-dc8d-44a9-ba73-37858d361ada","health":{"status":"HEALTH_WARN","checks":{"OSDMAP_FLAGS":{"severity":"HEALTH_WARN","summary":{"message":"noscrub flag(s) set","count":7},"muted":false},"PG_DEGRADED":{"severity":"HEALTH_WARN","summary":{"message":"Degraded data redundancy: 7612/326805 objects degraded (2.329%), 1 pg degraded, 8 pgs undersized","count":9},"muted":false},"SLOW_OPS":{"severity":"HEALTH_WARN","summary":{"message":"0 slow ops, oldest one blocked for 33 sec, osd.9 has slow ops","count":1},"muted":false}},"mutes":[]},"election_epoch":8,"quorum":[0,1,2],"quorum_names":["a","b","c"],"quorum_age":347,"monmap":{"epoch":1,"min_mon_release_name":"vampire","num_mons":3},"osdmap":{"epoch":191,"num_osds":16,"num_up_osds":16,"osd_up_since":1794294048,"num_in_osds":16,"osd_in_since":1794293987,"num_remapped_pgs":8},"pgmap":{"pgs_by_state":[{"state_name":"active+clean","count":8},{"state_name":"active+recovering+undersized+remapped","count":4},{"state_name":"active+recovering+undersized","count":3},{"state_name":"active+recovery_wait+undersized+degraded+remapped","count":1}],"num_pgs":16,"num_pools":1,"num_objects":108935,"data_bytes":7139098648,"bytes_used":13903589376,"bytes_avail":1532284637184,"bytes_total":1546188226560,"degraded_objects":7612,"degraded_total":326805,"degraded_ratio":0.023292177292269088,"misplaced_objects":66954,"misplaced_total":326805,"misplaced_ratio":0.20487446642493229,"recovering_objects_per_sec":97,"recovering_bytes_per_sec":6409213,"recovering_keys_per_sec":0,"num_objects_recovered":587,"num_bytes_recovered":38469632,"num_keys_recovered":0,"write_bytes_sec":0,"read_op_per_sec":0,"write_op_per_sec":33},"fsmap":{"epoch":1,"btime":"2026-11-10T06:59:42:883361+0000","by_rank":[],"up:standby":0},"mgrmap":{"available":true,"active_name":"x","active_since":"2026-11-10T06:59:45.661006+0000","num_standbys":1,"standbys":["y"],"modules":["iostat","nfs","nvmeof"],"services":{}},"servicemap":{"epoch":10,"modified":"2026-11-10T07:05:05.749826+0000","services":{}},"progress_events":{}}
...
2026-11-10T07:42:17.558 INFO:tasks.thrashosds.thrasher:Choosing PG 5.b with acting set []
2026-11-10T07:42:17.561 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_ceph-ci_89e00bc9e1ed2bf8c649a810d34fbd74f4bc5cd5/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_ceph-ci_89e00bc9e1ed2bf8c649a810d34fbd74f4bc5cd5/qa/tasks/ceph_manager.py", line 1513, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/git.ceph.com_ceph-ci_89e00bc9e1ed2bf8c649a810d34fbd74f4bc5cd5/qa/tasks/ceph_manager.py", line 1046, in test_pool_min_size
    assert most_killable < len(acting_set)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
</pre>

/a/akupczyk-2025-02-20_15:14:45-rados-aclamk-testing-ganymede-2025-02-20-0826-distro-default-smithi/8143752

description: rados/thrash/{0-size-min-size-overrides/2-size-2-min-size 1-pg-log-overrides/normal_pg_log 2-recovery-overrides/{more-partial-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-5} backoff/peering_and_degraded ceph clusters/{fixed-4 openstack} crc-failures/bad_map_crc_failure d-balancer/on mon_election/classic msgr-failures/osd-dispatch-delay msgr/async-v1only objectstore/{bluestore-options/write$/{write_random} 
bluestore/bluestore-stupid} rados supported-random-distro$/{centos_latest} thrashers/default_host thrashosds-health workloads/rados_api_tests}

"wait for recovery" assertion after pg went into "undersized+peered" :

<pre>
{
  "pgs_by_state": [
    {
      "state_name": "active+clean",
      "count": 130
    },
    {
      "state_name": "active+clean+remapped",
      "count": 6
    },
    {
      "state_name": "undersized+peered",
      "count": 1
    }
  ],
  "num_pgs": 137,
  "num_pools": 6,
  "num_objects": 588,
  "data_bytes": 598349,
  "bytes_used": 213340160,
  "bytes_avail": 193060188160,
  "bytes_total": 193273528320,
  "inactive_pgs_ratio": 0.0072992700152099133,
  "misplaced_objects": 58,
  "misplaced_total": 1176,
  "misplaced_ratio": 0.049319727891156455
}
</pre>

Later in teuthology :
<pre>
2025-02-25T09:32:50.663 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fa4cf4c16a7565f68369f71fd434146bcf0e71fa/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fa4cf4c16a7565f68369f71fd434146bcf0e71fa/qa/tasks/ceph_manager.py", line 1488, in _do_thrash
    self.ceph_manager.wait_for_recovery(
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fa4cf4c16a7565f68369f71fd434146bcf0e71fa/qa/tasks/ceph_manager.py", line 3015, in wait_for_recovery
    assert now - start < timeout, \
AssertionError: wait_for_recovery: failed before timeout expired
</pre>

/a/jayaprakash-2026-04-01_18:25:08-rados-wip-jaya-bs-testing1-01-04-2026-distro-default-trial/129720

<pre>
description: rados/thrash/{0-size-min-size-overrides/2-size-2-min-size 1-pg-log-overrides/normal_pg_log
  2-recovery-overrides/{more-active-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-1}
  backoff/peering_and_degraded ceph clusters/{fixed-4} crc-failures/bad_map_crc_failure
  d-balancer/read mon_election/classic msgr-failures/osd-dispatch-delay msgr/async-v2only
  objectstore/{bluestore/{alloc$/{bitmap} base mem$/{low} onode-segment$/{256K} write$/{v1/{compr$/{yes$/{zlib}}
  v1}}}} rados supported-random-distro$/{rpm_latest} thrashers/mapgap thrashosds-health
  workloads/rados_api_tests}
</pre>

Observed "wait for recovery" assertion failure with many "laggy" and "scrubbing" PGs

PG states prior to failure:

<pre>
{
  "pgs_by_state": [
    {
      "state_name": "active+clean",
      "count": 1098
    },
    {
      "state_name": "active+clean+scrubbing",
      "count": 15
    },
    {
      "state_name": "active+clean+laggy",
      "count": 7
    },
    {
      "state_name": "active+recovering+degraded+laggy",
      "count": 1
    }
  ],
  "num_pgs": 1121,
  "num_pools": 39,
  "num_objects": 11,
  "data_bytes": 590644,
  "bytes_used": 1718177792,
  "bytes_avail": 1447833284608,
  "bytes_total": 1449551462400,
  "degraded_objects": 1,
  "degraded_total": 22,
  "degraded_ratio": 0.045454545454545456
}
</pre>

Later in Teuthology :

<pre>
2026-04-01T21:13:43.820 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fb0afc0342c7b171846fb021030342d5ea2255d7/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fb0afc0342c7b171846fb021030342d5ea2255d7/qa/tasks/ceph_manager.py", line 1503, in _do_thrash
    self.test_map_discontinuity()
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fb0afc0342c7b171846fb021030342d5ea2255d7/qa/tasks/ceph_manager.py", line 1281, in test_map_discontinuity
    self.ceph_manager.wait_for_clean(
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fb0afc0342c7b171846fb021030342d5ea2255d7/qa/tasks/ceph_manager.py", line 2955, in wait_for_clean
    assert time.time() - start < timeout, \
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: wait_for_clean: failed before timeout expired
</pre>

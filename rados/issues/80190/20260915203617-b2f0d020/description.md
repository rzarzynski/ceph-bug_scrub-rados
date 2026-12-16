/a/skanta-2026-08-25_00:08:14-rados-wip-bharath11-testing-20260824.222329-main-distro-default-trial/510637

description: Description: rados/thrash/{0-size-min-size-overrides/3-size-2-min-size 1-pg-log-overrides/short_pg_log 2-recovery-overrides/{more-async-partial-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-3} backoff/normal ceph clusters/{fixed-4} crc-failures/default d-balancer/crush-compat mon_election/connectivity msgr-failures/osd-dispatch-delay msgr/async-v1only objectstore/{bluestore/{alloc$/{btree} base mem$/{low} onode-segment$/{none} write$/{v1/{compr$/{yes$/{zlib}} v1}}}} rados supported-random-distro/{centos_9.stream} thrashers/morepggrow thrashosds-health workloads/pool-snaps-few-objects}

Test is being failed due to hitting the timeout of 600 seconds waiting for snap trimming to complete, which the test does before removing pools

<pre>
2026-08-25T04:07:30.077 INFO:tasks.ceph.ceph_manager.ceph:pg 3.2ee in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:07:30.077 INFO:tasks.ceph.ceph_manager.ceph:pg 3.2e6 in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:07:30.077 INFO:tasks.ceph.ceph_manager.ceph:pg 3.2e1 in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:07:30.077 INFO:tasks.ceph.ceph_manager.ceph:pg 3.2e0 in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:07:30.077 INFO:tasks.ceph.ceph_manager.ceph:pg 3.2dc in trimming, state: active+clean+snaptrim_wait
...
2026-08-25T04:17:29.168 INFO:tasks.ceph.ceph_manager.ceph:pg 3.123 in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:17:29.168 INFO:tasks.ceph.ceph_manager.ceph:pg 3.163 in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:17:29.168 INFO:tasks.ceph.ceph_manager.ceph:pg 3.16d in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:17:29.168 INFO:tasks.ceph.ceph_manager.ceph:pg 3.1ad in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:17:29.168 INFO:tasks.ceph.ceph_manager.ceph:pg 3.1f9 in trimming, state: active+clean+snaptrim_wait
2026-08-25T04:17:39.169 ERROR:teuthology:Uncaught exception (Hub)
Traceback (most recent call last):
  File "src/gevent/greenlet.py", line 900, in gevent._gevent_cgreenlet.Greenlet.run
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_7094bd4b2a8d5358ee912f14a4c888a2efc917ca/qa/tasks/rados.py", line 363, in thread
    manager.wait_snap_trimming_complete(pool)
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_7094bd4b2a8d5358ee912f14a4c888a2efc917ca/qa/tasks/ceph_manager.py", line 2612, in wait_snap_trimming_complete
    assert (now - start) < FATAL_TIMEOUT, \
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: failed to complete snap trimming before timeout
</pre>

While POOL_APP_NOT_ENABLED is in the log-ignorelist, the test is still failing as ceph_manager task waits for cluster to be healthy.
/a/skanta-2025-08-21_23:24:45-rados-wip-bharath7-testing-2025-08-19-0959-distro-default-smithi/8457137

<pre>
2025-08-22T00:08:56.323 INFO:teuthology.orchestra.run.smithi074.stdout:{"status":"HEALTH_WARN","checks":{"POOL_APP_NOT_ENABLED":{"severity":"HEALTH_WARN","summary":{"message":"1 pool(s) do not have an application enabled","count":1},"muted":false}},"mutes":[]}
2025-08-22T00:08:56.975 INFO:journalctl@ceph.mon.a.smithi074.stdout:Aug 22 00:08:56 smithi074 ceph-mon[32284]: osdmap e173: 12 total, 12 up, 12 in
2025-08-22T00:08:56.975 INFO:journalctl@ceph.mon.a.smithi074.stdout:Aug 22 00:08:56 smithi074 ceph-mon[32284]: from='client.? 172.21.15.74:0/4276406223' entity='client.admin' cmd={"prefix": "health", "format": "json"} : dispatch
2025-08-22T00:08:57.117 INFO:tasks.cephadm:Teardown begin
2025-08-22T00:08:57.118 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_c9986ad400a1e25fcd55bdfe499ed247e51ac465/teuthology/contextutil.py", line 32, in nested
    yield vars
  File "/home/teuthworker/src/github.com_ceph_ceph-c_c381f32cc5e522d66c67ee02643818a215fcc136/qa/tasks/cephadm.py", line 2417, in task
    healthy(ctx=ctx, config=config)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_c381f32cc5e522d66c67ee02643818a215fcc136/qa/tasks/ceph.py", line 1558, in healthy
    manager.wait_until_healthy(timeout=300)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_c381f32cc5e522d66c67ee02643818a215fcc136/qa/tasks/ceph_manager.py", line 3382, in wait_until_healthy
    assert time.time() - start < timeout, \
AssertionError: timeout expired in wait_until_healthy
</pre>

HEALTH_WARN from monitor: 
<pre>
2025-08-22T00:08:56.598+0000 7faee9312640 20 mon.a@0(leader).mgrstat health checks:
{
    "POOL_APP_NOT_ENABLED": {
        "severity": "HEALTH_WARN",
        "summary": {
            "message": "1 pool(s) do not have an application enabled",
            "count": 1
        },
        "detail": [
            {
                "message": "application not enabled on pool '.mgr'"
            },
            {
                "message": "use 'ceph osd pool application enable <pool-name> <app-name>', where <app-name> is 'cephfs', 'rbd', 'rgw', or freeform for custom applications."
            }
        ]
    }
</pre>


description: rados/thrash-old-clients/{0-distro$/{centos_9.stream} 0-size-min-size-overrides/3-size-2-min-size
    1-install/squid backoff/normal ceph clusters/{three-plus-one} d-balancer/on mon_election/classic
    msgr-failures/osd-delay rados thrashers/default thrashosds-health workloads/radosbench}

Noticed a similar failure here - https://pulpito.ceph.com/teuthology-2025-08-17_20:00:46-rados-main-distro-default-smithi/8446509/

/a/yuriw-2023-03-17_23:38:21-rados-reef-distro-default-smithi/7212349
<pre><code class="text">
2023-03-19T11:11:57.989 INFO:tasks.workunit.client.0.smithi196.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-last-epoch-clean.sh:88: check_floor_pool_greater_than_pool:  return 0
2023-03-19T11:11:57.989 INFO:tasks.workunit.client.0.smithi196.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-last-epoch-clean.sh:271: TEST_mon_last_clean_epoch:  get_fc_lc_diff
2023-03-19T11:11:57.989 INFO:tasks.workunit.client.0.smithi196.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-last-epoch-clean.sh:130: get_fc_lc_diff:  ceph report
2023-03-19T11:11:57.989 INFO:tasks.workunit.client.0.smithi196.stderr:report 3882453466
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-last-epoch-clean.sh:130: get_fc_lc_diff:  report='{
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:    "cluster_fingerprint": "9a4a09ae-ef7e-4e5f-84dc-e8d35e44d093",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:    "version": "18.0.0-2743-ga6dd6683",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:    "commit": "a6dd66830c12498d02f3894e352dd8b49a7bab4c",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:    "timestamp": "2023-03-19T10:40:49.480664+0000",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:    "tag": "",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:    "health": {
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:        "status": "HEALTH_WARN",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:        "checks": {
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:            "PG_DEGRADED": {
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                "severity": "HEALTH_WARN",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                "summary": {
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                    "message": "Degraded data redundancy: 32 pgs undersized",
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                    "count": 32
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                },
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                "detail": [
2023-03-19T11:11:57.990 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.0 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1 is stuck undersized for 8m, current state active+undersized, last acting [0,1]"
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.431 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.2 is stuck undersized for 8m, current state active+undersized, last acting [0,1]"
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.3 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.4 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.5 is stuck undersized for 8m, current state active+undersized, last acting [0,1]"
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.6 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.7 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.432 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.8 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.433 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.433 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:11:58.433 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.9 is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:11:58.433 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:11:58.433 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
...
2023-03-19T11:12:00.408 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:12:00.408 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1a is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1b is stuck undersized for 8m, current state active+undersized, last acting [0,1]"
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1c is stuck undersized for 8m, current state active+undersized, last acting [0,1]"
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:12:00.749 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:12:00.750 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1d is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:12:01.572 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:12:01.572 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:12:01.572 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1e is stuck undersized for 8m, current state active+undersized, last acting [1,0]"
2023-03-19T11:12:01.572 INFO:tasks.workunit.client.0.smithi196.stderr:                    },
2023-03-19T11:12:01.572 INFO:tasks.workunit.client.0.smithi196.stderr:                    {
2023-03-19T11:12:01.572 INFO:tasks.workunit.client.0.smithi196.stderr:                        "message": "pg 1.1f is stuck undersized for 8m, current state active+undersized, last acting [0,1]"
2023-03-19T11:12:02.277 INFO:tasks.workunit.client.0.smithi196.stderr:                    }
2023-03-19T11:12:02.277 INFO:tasks.workunit.client.0.smithi196.stderr:                ],
...
2023-03-19T11:14:22.979 DEBUG:teuthology.orchestra.run:timed out waiting; will kill: <Greenlet at 0x7fbe0f745480: _run>
2023-03-19T11:14:22.979 INFO:tasks.workunit:Stopping ['mon'] on client.0...
2023-03-19T11:14:25.339 DEBUG:teuthology.orchestra.run.smithi196:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2023-03-19T11:14:25.626 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
</code></pre>

/a/yuriw-2023-03-14_20:10:47-rados-wip-yuri-testing-2023-03-14-0714-reef-distro-default-smithi/7207210
/a/yuriw-2023-03-15_23:30:58-rados-wip-yuri4-testing-2023-03-15-1418-distro-default-smithi/7209741

Seems like another test possibly affected by https://tracker.ceph.com/issues/59127, which, based purely on observation, seems to have improved in the lab.

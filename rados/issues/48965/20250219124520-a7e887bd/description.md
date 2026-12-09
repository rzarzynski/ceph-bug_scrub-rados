<pre>
2021-01-22T05:50:55.954 INFO:tasks.workunit.client.0.smithi120.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1595: wait_for_clean:  cur_active_clean=49
2021-01-22T05:50:55.955 INFO:tasks.workunit.client.0.smithi120.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1596: wait_for_clean:  get_num_pgs
2021-01-22T05:50:55.955 INFO:tasks.workunit.client.0.smithi120.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1363: get_num_pgs:  ceph --format json status
2021-01-22T05:50:55.956 INFO:tasks.workunit.client.0.smithi120.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1363: get_num_pgs:  jq .pgmap.num_pgs
2021-01-22T05:50:56.444 INFO:tasks.workunit.client.0.smithi120.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1596: wait_for_clean:  test 49 = 50
2021-01-22T05:50:56.444 INFO:tasks.workunit.client.0.smithi120.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1597: wait_for_clean:  test 49 '!=' 49

2021-01-22T05:50:56.905 INFO:tasks.workunit.client.0.smithi120.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1603: wait_for_clean:  ceph report
2021-01-22T05:50:57.385 INFO:tasks.workunit.client.0.smithi120.stdout:{
2021-01-22T05:50:57.386 INFO:tasks.workunit.client.0.smithi120.stdout:    "cluster_fingerprint": "e2a8c01f-e5b6-4855-a8d0-d2ee11a49585",
2021-01-22T05:50:57.386 INFO:tasks.workunit.client.0.smithi120.stdout:    "version": "16.0.0-9199-gbeb00bd2",
2021-01-22T05:50:57.386 INFO:tasks.workunit.client.0.smithi120.stdout:    "commit": "beb00bd2a8ecc486fc6ddbe00cf9e4cb4bc20509",
2021-01-22T05:50:57.387 INFO:tasks.workunit.client.0.smithi120.stdout:    "timestamp": "2021-01-22T05:50:57.384579+0000",
2021-01-22T05:50:57.387 INFO:tasks.workunit.client.0.smithi120.stdout:    "tag": "",
2021-01-22T05:50:57.387 INFO:tasks.workunit.client.0.smithi120.stdout:    "health": {
2021-01-22T05:50:57.387 INFO:tasks.workunit.client.0.smithi120.stdout:        "status": "HEALTH_WARN",
2021-01-22T05:50:57.387 INFO:tasks.workunit.client.0.smithi120.stdout:        "checks": {
2021-01-22T05:50:57.388 INFO:tasks.workunit.client.0.smithi120.stdout:            "PG_AVAILABILITY": {
2021-01-22T05:50:57.388 INFO:tasks.workunit.client.0.smithi120.stdout:                "severity": "HEALTH_WARN",
2021-01-22T05:50:57.388 INFO:tasks.workunit.client.0.smithi120.stdout:                "summary": {
2021-01-22T05:50:57.388 INFO:tasks.workunit.client.0.smithi120.stdout:                    "message": "Reduced data availability: 1 pg stale",
2021-01-22T05:50:57.388 INFO:tasks.workunit.client.0.smithi120.stdout:                    "count": 1
2021-01-22T05:50:57.389 INFO:tasks.workunit.client.0.smithi120.stdout:                },
2021-01-22T05:50:57.389 INFO:tasks.workunit.client.0.smithi120.stdout:                "detail": [
2021-01-22T05:50:57.389 INFO:tasks.workunit.client.0.smithi120.stdout:                    {
2021-01-22T05:50:57.389 INFO:tasks.workunit.client.0.smithi120.stdout:                        "message": "pg 1.0 is stuck stale for 2m, current state stale+active+clean, last acting [1]"
2021-01-22T05:50:57.389 INFO:tasks.workunit.client.0.smithi120.stdout:                    }
2021-01-22T05:50:57.390 INFO:tasks.workunit.client.0.smithi120.stdout:                ],



2021-01-22T05:50:57.630 INFO:tasks.workunit.client.0.smithi120.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1604: wait_for_clean:  return 1
2021-01-22T05:50:57.630 INFO:tasks.workunit.client.0.smithi120.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-force-create-pg.sh:45: TEST_reuse_id:  return 1
</pre>

/a/teuthology-2021-01-21_07:01:02-rados-master-distro-basic-smithi/5807076

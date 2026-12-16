Seen in: /a/yuriw-2024-07-16_01:05:51-rados-wip-yuri6-testing-2024-07-15-1335-distro-default-smithi/7803389
rados/standalone/{supported-random-distro$/{ubuntu_latest} workloads/misc}

From teuthology.log:
<pre>
2024-07-17T01:06:20.396 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:147: TEST_check_version_health_2:  ceph health detail
2024-07-17T01:06:20.986 INFO:tasks.workunit.client.0.smithi176.stdout:HEALTH_WARN There are daemons running an older version of ceph
2024-07-17T01:06:20.986 INFO:tasks.workunit.client.0.smithi176.stdout:[WRN] DAEMON_OLD_VERSION: There are daemons running an older version of ceph
2024-07-17T01:06:20.986 INFO:tasks.workunit.client.0.smithi176.stdout:    mon.b mds. are running an older version of ceph: 01.00.00-gversion-test
2024-07-17T01:06:21.002 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:149: TEST_check_version_health_2:  ceph health detail
2024-07-17T01:06:21.002 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:149: TEST_check_version_health_2:  grep -q 'HEALTH_WARN .*There are daemons running an older version of ceph'
2024-07-17T01:06:21.681 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:150: TEST_check_version_health_2:  ceph health detail
2024-07-17T01:06:21.681 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:150: TEST_check_version_health_2:  grep -q '^[[]WRN[]] DAEMON_OLD_VERSION: There are daemons running an older version of ceph'
2024-07-17T01:06:22.305 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:151: TEST_check_version_health_2:  ceph health detail
2024-07-17T01:06:22.305 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:151: TEST_check_version_health_2:  grep -q 'mon.b mds.m are running an older version of ceph: 01.00.00-gversion-test'
2024-07-17T01:06:23.008 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:151: TEST_check_version_health_2:  return 1
2024-07-17T01:06:23.009 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/misc/ver-health.sh:34: run:  return 1
2024-07-17T01:06:23.009 INFO:tasks.workunit.client.0.smithi176.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2332: main:  code=1
</pre>

From mon.a:
<pre>
2024-07-17T01:06:22.938+0000 7f89614a5640 20 mon.a@0(leader).health dump:{
    "quorum_health": {},
    "leader_health": {
        "DAEMON_OLD_VERSION": {
            "severity": "HEALTH_WARN",
            "summary": {
                "message": "There are daemons running an older version of ceph",
                "count": 1
            },
            "detail": [
                {
                    "message": "mon.b mds. are running an older version of ceph: 01.00.00-gversion-test"
                }
            ]
        }
    }
}

</pre>

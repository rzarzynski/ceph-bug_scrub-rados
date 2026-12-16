/a/yuriw-2026-10-16_15:50:03-rados-tentacle-release-distro-default-trial/646845
<pre>
2026-10-16T19:08:48.871 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:132: TEST_availablity_score:  ceph -s
2026-10-16T19:08:49.126 INFO:tasks.workunit.client.0.trial150.stdout:  cluster:
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:    id:     4ba9f032-b4a4-4032-a5c0-87784f869d42
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:    health: HEALTH_WARN
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:            9/20 objects unfound (45.000%)
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:            1 osds down
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:            Degraded data redundancy: 29/40 objects degraded (72.500%), 19 pgs degraded
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:  services:
2026-10-16T19:08:49.127 INFO:tasks.workunit.client.0.trial150.stdout:    mon: 1 daemons, quorum a (age 2m) [leader: a]
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:    mgr: x(active, since 2m)
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:    osd: 3 osds: 2 up (since 10s), 3 in (since 2m)
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:  data:
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:    pools:   1 pools, 64 pgs
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:    objects: 20 objects, 135 KiB
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:    usage:   80 MiB used, 300 GiB / 300 GiB avail
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:    pgs:     29/40 objects degraded (72.500%)
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:             9/20 objects unfound (45.000%)
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:             31 active+undersized
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:             14 active+clean
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:             7  active+recovery_wait+undersized+degraded
2026-10-16T19:08:49.128 INFO:tasks.workunit.client.0.trial150.stdout:             6  active+undersized+degraded
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:             4  active+recovery_wait+degraded
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:             1  active+recovering+degraded
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:             1  active+recovering+undersized+degraded
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:  io:
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:    client:   9.8 KiB/s wr, 0 op/s rd, 1 op/s wr
2026-10-16T19:08:49.129 INFO:tasks.workunit.client.0.trial150.stdout:
2026-10-16T19:08:49.138 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:133: TEST_availablity_score:  ceph osd pool availability-status
2026-10-16T19:08:49.332 INFO:tasks.workunit.client.0.trial150.stdout:POOL  UPTIME  DOWNTIME  NUMFAILURES  MTBF  MTTR  SCORE  AVAILABLE
2026-10-16T19:08:49.333 INFO:tasks.workunit.client.0.trial150.stdout:foo       2m        0s            1    2m    0s      1          0
2026-10-16T19:08:49.344 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:134: TEST_availablity_score:  ceph osd pool availability-status
2026-10-16T19:08:49.345 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:134: TEST_availablity_score:  grep -w foo
2026-10-16T19:08:49.545 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:134: TEST_availablity_score:  AVAILABILITY_STATUS='foo       2m        0s            1    2m    0s      1          0'
2026-10-16T19:08:49.546 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:135: TEST_availablity_score:  echo 'foo       2m        0s            1    2m    0s      1          0'
2026-10-16T19:08:49.546 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:135: TEST_availablity_score:  awk '{print $8}'
2026-10-16T19:08:49.547 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:135: TEST_availablity_score:  IS_AVAILABLE=0
2026-10-16T19:08:49.548 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:136: TEST_availablity_score:  echo 'foo       2m        0s            1    2m    0s      1          0'
2026-10-16T19:08:49.548 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:136: TEST_availablity_score:  awk '{print $7}'
2026-10-16T19:08:49.550 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:136: TEST_availablity_score:  NEW_SCORE=1
2026-10-16T19:08:49.550 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:137: TEST_availablity_score:  '[' 0 -ne 0 ']'
2026-10-16T19:08:49.550 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:141: TEST_availablity_score:  echo '1 >= 1'
2026-10-16T19:08:49.551 INFO:tasks.workunit.client.0.trial150.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:141: TEST_availablity_score:  bc -l
2026-10-16T19:08:49.551 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:141: TEST_availablity_score:  ((  1  ))
2026-10-16T19:08:49.552 INFO:tasks.workunit.client.0.trial150.stdout:Failed: Availability score for the pool did not drop
2026-10-16T19:08:49.553 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:142: TEST_availablity_score:  echo 'Failed: Availability score for the pool did not drop'
2026-10-16T19:08:49.553 INFO:tasks.workunit.client.0.trial150.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:143: TEST_availablity_score:  return 1
</pre>

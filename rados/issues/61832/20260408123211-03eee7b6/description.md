(after having deleted 61785, reported by @RishabhDave)


<pre>
https://pulpito.ceph.com/rishabh-2023-06-22_10:54:41-rados-wip-rishabh-improvements-authmon-distro-default-smithi/7311298

2023-06-22T11:34:04.663 INFO:tasks.workunit.client.0.smithi133.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-dump.sh:152: TEST_recover_unexpected:  grep +scrubbing
2023-06-22T11:34:04.965 INFO:tasks.workunit.client.0.smithi133.stderr:dumped pgs
2023-06-22T11:34:04.974 INFO:tasks.workunit.client.0.smithi133.stdout:3.4           51                   0         0          0        0  417792            0           0   51         0        51  active+clean+scrubbing  2023-06-22T11:33:53.262076+0000    44'51     47:81  [1,2,4]           1  [1,2,4]               1         0'0  2023-06-15T11:30:58.070329+0000              0'0  2023-06-22T11:25:26.028922+0000              0                    0  scrubbing for 3s                                                          50                0
2023-06-22T11:34:04.975 INFO:tasks.workunit.client.0.smithi133.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-dump.sh:153: TEST_recover_unexpected:  echo 'ERROR: Extra scrubs after test completion...not expected'
2023-06-22T11:34:04.975 INFO:tasks.workunit.client.0.smithi133.stdout:ERROR: Extra scrubs after test completion...not expected
2023-06-22T11:34:04.977 INFO:tasks.workunit.client.0.smithi133.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-dump.sh:154: TEST_recover_unexpected:  return 1
2023-06-22T11:34:04.977 INFO:tasks.workunit.client.0.smithi133.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-dump.sh:46: run:  return 1
</pre>

This failure has been seen before - https://tracker.ceph.com/issues/58797#note-5. Thanks for Laura for find this out.

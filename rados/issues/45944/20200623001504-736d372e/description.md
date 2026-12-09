<pre>
2020-06-07T01:32:18.288 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:144: TEST_osd_stop:  sleep 15
2020-06-07T01:32:33.290 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:145: TEST_osd_stop:  ceph osd tree
2020-06-07T01:32:33.290 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:145: TEST_osd_stop:  grep down
2020-06-07T01:32:33.291 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:145: TEST_osd_stop:  grep osd.0
2020-06-07T01:32:33.644 INFO:tasks.workunit.client.0.smithi105.stdout: 0    hdd  0.09769          osd.0         down   1.00000  1.00000
2020-06-07T01:32:33.645 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:146: TEST_osd_stop:  ps -p 640980
2020-06-07T01:32:33.650 INFO:tasks.workunit.client.0.smithi105.stdout:    PID TTY          TIME CMD
2020-06-07T01:32:33.650 INFO:tasks.workunit.client.0.smithi105.stdout: 640980 ?        00:00:00 ceph-osd
2020-06-07T01:32:33.650 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:146: TEST_osd_stop:  return 1
2020-06-07T01:32:33.651 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:33: run:  return 1
2020-06-07T01:32:33.651 INFO:tasks.workunit.client.0.smithi105.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2149: main:  code=1
</pre>

/a/yuriw-2020-06-06_21:25:23-rados-wip-yuri-master_6.6.20-distro-basic-smithi/5122912

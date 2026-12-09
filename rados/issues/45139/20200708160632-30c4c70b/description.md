<pre>
2020-04-11T00:34:22.875 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:47: markdown_N_impl:  grep osd.0
2020-04-11T00:34:22.875 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:47: markdown_N_impl:  grep up
2020-04-11T00:34:23.207 INFO:tasks.workunit.client.0.smithi129.stdout: 0    hdd  0.09769          osd.0           up   1.00000  1.00000
2020-04-11T00:34:23.207 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:52: markdown_N_impl:  unset CEPH_CLI_TEST_DUP_COMMAND
2020-04-11T00:34:23.207 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:52: markdown_N_impl:  ceph osd down 0
2020-04-11T00:34:23.570 INFO:tasks.workunit.client.0.smithi129.stderr:marked down osd.0.
2020-04-11T00:34:23.578 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:53: markdown_N_impl:  sleep 10
2020-04-11T00:34:33.580 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:42: markdown_N_impl:  for i in `seq 1 $markdown_times`
2020-04-11T00:34:33.580 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:45: markdown_N_impl:  ceph tell osd.0 get_latest_osdmap
2020-04-11T00:34:33.671 INFO:tasks.workunit.client.0.smithi129.stderr:Error ENXIO: problem getting command descriptions from osd.0
2020-04-11T00:34:33.672 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:45: markdown_N_impl:  return 1
2020-04-11T00:34:33.672 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:101: TEST_markdown_boot:  sleep 15
2020-04-11T00:34:48.673 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:102: TEST_markdown_boot:  ceph tell osd.0 get_latest_osdmap
2020-04-11T00:34:48.763 INFO:tasks.workunit.client.0.smithi129.stderr:Error ENXIO: problem getting command descriptions from osd.0
2020-04-11T00:34:48.765 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:102: TEST_markdown_boot:  return 1
2020-04-11T00:34:48.765 INFO:tasks.workunit.client.0.smithi129.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-markdown.sh:33: run:  return 1
</pre>

/a/nojha-2020-04-10_22:42:57-rados:standalone-master-distro-basic-smithi/4943808/

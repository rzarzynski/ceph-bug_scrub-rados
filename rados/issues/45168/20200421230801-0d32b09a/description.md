<pre>
2020-04-21T00:09:01.717 INFO:tasks.workunit.client.0.smithi188.stderr://home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2051: test_mon_osd_pool_set:  sed -e 's/pg_num: //'
2020-04-21T00:09:02.026 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2051: test_mon_osd_pool_set:  old_pgs=10
2020-04-21T00:09:02.027 INFO:tasks.workunit.client.0.smithi188.stderr://home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2052: test_mon_osd_pool_set:  ceph osd stat --format json
2020-04-21T00:09:02.027 INFO:tasks.workunit.client.0.smithi188.stderr://home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2052: test_mon_osd_pool_set:  jq .num_osds
2020-04-21T00:09:02.330 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2052: test_mon_osd_pool_set:  new_pgs=11
2020-04-21T00:09:02.330 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2053: test_mon_osd_pool_set:  expect_false ceph osd pool set pool_getset pg_num 11
2020-04-21T00:09:02.330 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:48: expect_false:  set -x
2020-04-21T00:09:02.331 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:49: expect_false:  ceph osd pool set pool_getset pg_num 11
2020-04-21T00:09:03.754 INFO:tasks.workunit.client.0.smithi188.stderr:specified pg_num 11 <= current 11
2020-04-21T00:09:03.765 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:49: expect_false:  return 1
2020-04-21T00:09:03.765 INFO:tasks.workunit.client.0.smithi188.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1: test_mon_osd_pool_set:  rm -fr /tmp/cephtool.xOl
2020-04-21T00:09:03.767 DEBUG:teuthology.orchestra.run:got remote process result: 1
2020-04-21T00:09:03.767 INFO:tasks.workunit:Stopping ['cephtool'] on client.0...
</pre>

/a/yuriw-2020-04-20_22:34:54-rados-wip-yuri2-testing-2020-04-20-1400-mimic-distro-basic-smithi/4971131/

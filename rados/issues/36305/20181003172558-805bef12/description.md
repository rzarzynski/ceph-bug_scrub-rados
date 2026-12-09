<pre>
2018-10-03T09:44:44.712 INFO:tasks.workunit.client.0.smithi156.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2344: test_mon_ping:  expect_false ceph ping mon.foo
2018-10-03T09:44:44.712 INFO:tasks.workunit.client.0.smithi156.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:48: expect_false:  set -x
2018-10-03T09:44:44.712 INFO:tasks.workunit.client.0.smithi156.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:49: expect_false:  ceph ping mon.foo
2018-10-03T09:44:44.778 INFO:tasks.workunit.client.0.smithi156.stderr:[errno 2] error calling ping_monitor
2018-10-03T09:44:44.785 INFO:tasks.workunit.client.0.smithi156.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:49: expect_false:  return 0
2018-10-03T09:44:44.785 INFO:tasks.workunit.client.0.smithi156.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2346: test_mon_ping:  ceph ping 'mon.*'
2018-10-03T09:44:44.921 INFO:tasks.workunit.client.0.smithi156.stderr:2018-10-03 09:44:44.931 7fcb35457700  0 -- - >> 172.21.15.156:6789/0 conn(0x7fcb30171e90 legacy :-1 s=CONNECTING_WAIT_BANNER_AND_IDENTIFY pgs=0 cs=0 l=0).fault initiating reconnect
2018-10-03T09:44:44.921 INFO:tasks.workunit.client.0.smithi156.stderr:2018-10-03 09:44:44.932 7fcb35457700  0 -- 172.21.15.156:36532/640350715 >> 172.21.15.156:6789/0 conn(0x7fcb30171e90 legacy :-1 s=CONNECTING_SEND_CONNECT_MSG pgs=0 cs=1 l=0).fault initiating reconnect
2018-10-03T09:44:44.921 INFO:tasks.workunit.client.0.smithi156.stderr:2018-10-03 09:44:44.932 7fcb35457700  0 -- 172.21.15.156:36532/640350715 >> 172.21.15.156:6789/0 conn(0x7fcb30171e90 legacy :-1 s=CONNECTING_SEND_CONNECT_MSG pgs=0 cs=2 l=0).handle_connect_reply_2 connect got RESETSESSION
2018-10-03T09:45:14.929 INFO:tasks.workunit.client.0.smithi156.stderr:[errno 110] error calling ping_monitor
2018-10-03T09:45:14.939 INFO:tasks.workunit.client.0.smithi156.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1: test_mon_ping:  rm -fr /tmp/cephtool.ZYr
2018-10-03T09:45:14.941 INFO:tasks.workunit:Stopping ['cephtool'] on client.0...
</pre>

/a/nojha-2018-10-02_20:12:26-rados-master-distro-basic-smithi/3094764/

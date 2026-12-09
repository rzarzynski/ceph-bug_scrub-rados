<pre>
2019-03-13T04:04:25.173 INFO:teuthology.orchestra.run.smithi204:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph quorum_status
2019-03-13T04:04:25.292 INFO:tasks.workunit.client.0.smithi022.stderr:compat weight-set already created
2019-03-13T04:04:25.305 INFO:tasks.workunit.client.0.smithi022.stderr:+ ceph osd crush weight-set ls
2019-03-13T04:04:25.306 INFO:tasks.workunit.client.0.smithi022.stderr:+ grep '(compat)'
</pre>
can fail.  /a/sage-2019-03-13_02:19:41-rados-wip-sage3-testing-2019-03-12-1657-distro-basic-smithi/3715050

like a zillion other places in OSDMonitor.cc, we look at the pending crush map and possibly reply with no action.  We need to repeat the checks on the committed osd/crush map.

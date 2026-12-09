Run : akupczyk-2025-06-09_15:27:19-rados-aclamk-testing-ganymede-2025-06-09-0715-tentacle-distro-default-smithi/8317430

Cause of Failure :
<pre>
failure_reason: '"2025-06-12T04:45:51.716759+0000 mon.a (mon.0) 529 : cluster [WRN]
  Health check failed: no active mgr (MGR_DOWN)" in cluster log'
</pre>

<pre>
2025-06-12T04:45:48.022 DEBUG:teuthology.orchestra.run.smithi064:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph mgr set down false
2025-06-12T04:45:48.912 DEBUG:teuthology.orchestra.run.smithi064:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph mgr fail a
2025-06-12T04:45:49.917 DEBUG:teuthology.orchestra.run.smithi064:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph mgr fail b
2025-06-12T04:45:50.921 DEBUG:teuthology.orchestra.run.smithi064:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph mgr fail c
2025-06-12T04:45:51.331 DEBUG:teuthology.orchestra.run.smithi064:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph mgr fail d
2025-06-12T04:45:51.738 DEBUG:teuthology.orchestra.run.smithi064:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph mgr module ls --format=json-pretty
</pre>

We’re shutting down those mgr daemons, and this action isn’t included in the ignore list.

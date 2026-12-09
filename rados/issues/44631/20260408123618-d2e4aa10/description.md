<pre>
2020-02-25T18:25:09.386 INFO:teuthology.orchestra.run.smithi156:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph --log-early pg dump --format=json
2020-02-25T18:27:09.619 DEBUG:teuthology.orchestra.run:got remote process result: 124
2020-02-25T18:27:09.620 ERROR:teuthology.run_tasks:Saw exception from tasks.
</pre>
/a/sage-2020-02-25_15:51:04-rados-wip-sage2-testing-2020-02-25-0704-distro-basic-smithi/4801824

no useful log. AFAICS prevoius pg dump commands hit the mon (get_command_descriptions) and then mgr (pg dump), but this particular command hit neither.

then again:
<pre>
2020-03-16T19:06:26.014 INFO:teuthology.orchestra.run.smithi072:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph --log-early pg dump --format=json
2020-03-16T19:08:26.035 DEBUG:teuthology.orchestra.run:got remote process result: 124
2020-03-16T19:08:26.035 ERROR:teuthology.contextutil:Saw exception from nested tasks
</pre>
/a/sage-2020-03-16_13:50:19-rados-wip-sage-testing-2020-03-15-1802-distro-basic-smithi/4860316

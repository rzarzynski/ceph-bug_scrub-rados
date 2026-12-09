/a/yuriw-2020-06-08_16:06:08-rados-wip-yuri2-testing-2020-06-08-1458-nautilus-distro-basic-smithi/5129565

<pre>
failure_reason: 'Command failed (workunit test rados/test.sh) on smithi137 with status 124
</pre>

<pre>
2020-06-09T04:50:14.854 INFO:tasks.workunit.client.0.smithi137.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/rados/test.sh: line 10: 16278 Terminated              bash -o pipefail -exc "ceph_test_rados_$f $color 2>&1 | tee ceph_test_rados_$ff.log | sed \"s/^/$r: /\""
</pre>

<pre>
2020-06-08T22:59:09.582 INFO:tasks.workunit.client.0.smithi137.stderr:+ for t in '"${!pids[@]}"'
2020-06-08T22:59:09.582 INFO:tasks.workunit.client.0.smithi137.stderr:+ pid=16278
2020-06-08T22:59:09.582 INFO:tasks.workunit.client.0.smithi137.stderr:+ wait 16278
</pre>

<pre>
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ echo 'test watch_notify on pid 16278'
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ pids[$f]=16278
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ ret=0
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ '[' 1 -eq 1 ']'
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ for t in '"${!pids[@]}"'
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ pid=15803
2020-06-08T22:50:15.186 INFO:tasks.workunit.client.0.smithi137.stderr:+ wait 15803
2020-06-08T22:50:15.187 INFO:tasks.workunit.client.0.smithi137.stderr:+ sed 's/^/    delete_pools_parallel: /'
2020-06-08T22:50:15.191 INFO:tasks.workunit.client.0.smithi137.stderr:+ bash -o pipefail -exc 'ceph_test_rados_watch_notify  2>&1 | tee ceph_test_rados_watch_notify.log | sed "s/^/             watch_notify: /"'
2020-06-08T22:50:15.198 INFO:tasks.workunit.client.0.smithi137.stderr:+ sed 's/^/             watch_notify: /'
2020-06-08T22:50:15.199 INFO:tasks.workunit.client.0.smithi137.stderr:+ ceph_test_rados_watch_notify
2020-06-08T22:50:15.211 INFO:tasks.workunit.client.0.smithi137.stderr:+ tee ceph_test_rados_watch_notify.log
</pre>

There's no ouput from ceph_test_rados_watch_notify.

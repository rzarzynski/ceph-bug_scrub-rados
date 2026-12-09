/a/yuriw-2020-05-29_15:51:00-rados-wip-yuri-testing-2020-05-28-2238-octopus-distro-basic-smithi/5103106

<pre>
failure_reason: 'Command failed (workunit test rados/test.sh) on smithi171 with status 124
</pre>

<pre>
2020-05-30T00:21:56.140 INFO:tasks.workunit.client.0.smithi171.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/rados/test.sh: line 10: 29766 Terminated              bash -o pipefail -exc "ceph_test_rados_$f $color 2>&1 | tee ceph_test_rados_$ff.log | sed \"s/^/$r: /\""
</pre>

<pre>
2020-05-29T18:34:03.473 INFO:tasks.workunit.client.0.smithi171.stderr:+ for t in "${!pids[@]}"
2020-05-29T18:34:03.473 INFO:tasks.workunit.client.0.smithi171.stderr:+ pid=29766
2020-05-29T18:34:03.473 INFO:tasks.workunit.client.0.smithi171.stderr:+ wait 29766
</pre>

<pre>
2020-05-29T18:21:56.350 INFO:tasks.workunit.client.0.smithi171.stdout:test delete_pools_parallel on pid 29766
2020-05-29T18:21:56.350 INFO:tasks.workunit.client.0.smithi171.stderr:+ ff=delete_pools_parallel
2020-05-29T18:21:56.351 INFO:tasks.workunit.client.0.smithi171.stderr:+ pid=29766
2020-05-29T18:21:56.351 INFO:tasks.workunit.client.0.smithi171.stderr:+ echo 'test delete_pools_parallel on pid 29766'
2020-05-29T18:21:56.351 INFO:tasks.workunit.client.0.smithi171.stderr:+ pids[$f]=29766
...
2020-05-29T18:21:56.351 INFO:tasks.workunit.client.0.smithi171.stderr:+ bash -o pipefail -exc 'ceph_test_rados_delete_pools_parallel  2>&1 | tee ceph_test_rados_delete_pools_parallel.log | sed "s/^/    delete_pools_parallel: /"'
2020-05-29T18:21:56.355 INFO:tasks.workunit.client.0.smithi171.stderr:+ sed 's/^/    delete_pools_parallel: /'
2020-05-29T18:21:56.355 INFO:tasks.workunit.client.0.smithi171.stderr:+ ceph_test_rados_delete_pools_parallel
2020-05-29T18:21:56.355 INFO:tasks.workunit.client.0.smithi171.stderr:+ tee ceph_test_rados_delete_pools_parallel.log
</pre>

There doesn't seem to be any output from the test so no idea why it hung I'm afraid.

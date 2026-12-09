qa/workunits/rbd/test_librbd_python.sh failure

<pre>
2019-07-20T02:52:47.319 INFO:tasks.workunit.client.0.smithi195.stderr:test_rbd.test_open_by_id ... /build/ceph-15.0.0-2883-gcd97739/src/common/config_proxy.h: In function 'void ConfigProxy::call_gate_leave(ConfigProxy::md_config_obs_t*)' thread 7fc95ffff700 time 2019-07-20T02:52:47.321386+0000
2019-07-20T02:52:47.319 INFO:tasks.workunit.client.0.smithi195.stderr:/build/ceph-15.0.0-2883-gcd97739/src/common/config_proxy.h: 70: FAILED ceph_assert(p != obs_call_gate.end())
2019-07-20T02:52:47.321 INFO:tasks.workunit.client.0.smithi195.stderr: ceph version 15.0.0-2883-gcd97739 (cd9773990537e645631dabc0c710de8e52a6e2d5) octopus (dev)
2019-07-20T02:52:47.321 INFO:tasks.workunit.client.0.smithi195.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x152) [0x7fc9a1e569ea]
2019-07-20T02:52:47.321 INFO:tasks.workunit.client.0.smithi195.stderr: 2: (ceph::__ceph_assertf_fail(char const*, char const*, int, char const*, char const*, ...)+0) [0x7fc9a1e56bc5]
2019-07-20T02:52:47.321 INFO:tasks.workunit.client.0.smithi195.stderr: 3: (()+0x586ff2) [0x7fc9a2174ff2]
2019-07-20T02:52:47.322 INFO:tasks.workunit.client.0.smithi195.stderr: 4: (FunctionContext::finish(int)+0x2c) [0x7fc9a1ef052c]
2019-07-20T02:52:47.322 INFO:tasks.workunit.client.0.smithi195.stderr: 5: (Context::complete(int)+0x9) [0x7fc9a1e963c9]
2019-07-20T02:52:47.322 INFO:tasks.workunit.client.0.smithi195.stderr: 6: (Finisher::finisher_thread_entry()+0x195) [0x7fc9a1ea9ba5]
2019-07-20T02:52:47.322 INFO:tasks.workunit.client.0.smithi195.stderr: 7: (()+0x76db) [0x7fc9addb76db]
2019-07-20T02:52:47.322 INFO:tasks.workunit.client.0.smithi195.stderr: 8: (clone()+0x3f) [0x7fc9ae0f088f]
2019-07-20T02:52:47.378 INFO:tasks.workunit.client.0.smithi195.stderr:Aborted (core dumped)
</pre>
/a/sage-2019-07-19_21:25:20-rados-master-distro-basic-smithi/4130702

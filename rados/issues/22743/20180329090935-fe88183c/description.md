Run: http://pulpito.ceph.com/teuthology-2018-01-19_01:15:02-upgrade:hammer-x-jewel-distro-basic-smithi/
Job: 2088826
Logs: http://qa-proxy.ceph.com/teuthology/teuthology-2018-01-19_01:15:02-upgrade:hammer-x-jewel-distro-basic-smithi/2088826/teuthology.log

<pre>
2018-01-21T16:58:24.901 INFO:tasks.rados.rados.0.smithi076.stderr:Error: finished tid 1 when last_acked_tid was 6
2018-01-21T16:58:24.906 INFO:tasks.rados.rados.0.smithi076.stderr:./test/osd/RadosModel.h: In function 'virtual void WriteOp::_finish(TestOp::CallbackInfo*)' thread 7f35dbfff700 time 2018-01-21 16:58:24.910783
2018-01-21T16:58:24.906 INFO:tasks.rados.rados.0.smithi076.stderr:./test/osd/RadosModel.h: 854: FAILED assert(0)
2018-01-21T16:58:24.906 INFO:tasks.rados.rados.0.smithi076.stderr: ceph version 0.94.10-85-ga8e54ce (a8e54cee69fc2fdc8df27f35ebe1b56444f43317)
2018-01-21T16:58:24.906 INFO:tasks.rados.rados.0.smithi076.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x8b) [0x4e147b]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 2: (WriteOp::_finish(TestOp::CallbackInfo*)+0x46e) [0x4c8bfe]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 3: (write_callback(void*, void*)+0x19) [0x4d8a79]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 4: (()+0x9526d) [0x7f35f4f3526d]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 5: (()+0x704c9) [0x7f35f4f104c9]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 6: (()+0x1351e8) [0x7f35f4fd51e8]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 7: (()+0x8184) [0x7f35f4a74184]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: 8: (clone()+0x6d) [0x7f35f33f4ffd]
2018-01-21T16:58:24.907 INFO:tasks.rados.rados.0.smithi076.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
</pre>

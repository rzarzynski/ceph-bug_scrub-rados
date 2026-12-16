/a/skanta-2025-08-05_23:48:19-rados-wip-bharath1-testing-2025-08-05-0512-distro-default-smithi/8427225

Issue was found with ec_optimisations turn on, prior to fix pack 2 being merged. Potentially possible this was fixed as part of that fix pack, but creating tracker just in case.

<pre>
2025-08-06T00:51:20.452 INFO:tasks.rados.rados.0.smithi038.stdout:update_object_version oid 25 v 1040 (ObjNum 587 snap 206 seq_num 587) dirty exists
2025-08-06T00:51:20.452 INFO:tasks.rados.rados.0.smithi038.stdout:1995:  left oid 25 (ObjNum 587 snap 206 seq_num 587)
2025-08-06T00:51:20.452 INFO:tasks.rados.rados.0.smithi038.stdout:1983:  finishing copy_from to smithi03842959-45
2025-08-06T00:51:20.459 INFO:tasks.rados.rados.0.smithi038.stderr:Error: oid 45 copy_from 34 returned error code -5
2025-08-06T00:51:20.459 INFO:tasks.rados.rados.0.smithi038.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/20.3.0-2073-ge01a69ae/rpm/el9/BUILD/ceph-20.3.0-2073-ge01a69ae/src/test/osd/RadosModel.h: In function 'virtual void CopyFromOp::_finish(TestOp::CallbackInfo*)' thread 7f8317fff640 time 2025-08-06T00:51:20.449726+0000
2025-08-06T00:51:20.459 INFO:tasks.rados.rados.0.smithi038.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/20.3.0-2073-ge01a69ae/rpm/el9/BUILD/ceph-20.3.0-2073-ge01a69ae/src/test/osd/RadosModel.h: 2150: ceph_abort_msg("abort() called")
2025-08-06T00:51:20.460 INFO:tasks.rados.rados.0.smithi038.stderr: ceph version 20.3.0-2073-ge01a69ae (e01a69ae762c04a0cfc1a44bf8a28832b8d8330f) tentacle (dev - RelWithDebInfo)
2025-08-06T00:51:20.460 INFO:tasks.rados.rados.0.smithi038.stderr: 1: /usr/lib64/ceph/libceph-common.so.2(+0x227707) [0x7f8321827707]
2025-08-06T00:51:20.460 INFO:tasks.rados.rados.0.smithi038.stderr: 2: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xcc) [0x7f8321798039]
2025-08-06T00:51:20.460 INFO:tasks.rados.rados.0.smithi038.stderr: 3: ceph_test_rados(+0x2baa4) [0x562b37742aa4]
2025-08-06T00:51:20.461 INFO:tasks.rados.rados.0.smithi038.stderr: 4: (write_callback(void*, void*)+0x1e) [0x562b3775184e]
2025-08-06T00:51:20.461 INFO:tasks.rados.rados.0.smithi038.stderr: 5: /lib64/librados.so.2(+0xa9589) [0x7f83221d4589]
2025-08-06T00:51:20.461 INFO:tasks.rados.rados.0.smithi038.stderr: 6: /lib64/librados.so.2(+0xa86ce) [0x7f83221d36ce]
2025-08-06T00:51:20.461 INFO:tasks.rados.rados.0.smithi038.stderr: 7: /lib64/librados.so.2(+0xa8b03) [0x7f83221d3b03]
2025-08-06T00:51:20.461 INFO:tasks.rados.rados.0.smithi038.stderr: 8: /lib64/librados.so.2(+0xd4296) [0x7f83221ff296]
2025-08-06T00:51:20.461 INFO:tasks.rados.rados.0.smithi038.stderr: 9: /lib64/librados.so.2(+0xc7317) [0x7f83221f2317]
2025-08-06T00:51:20.462 INFO:tasks.rados.rados.0.smithi038.stderr: 10: /lib64/libstdc++.so.6(+0xdbae4) [0x7f8320cdbae4]
2025-08-06T00:51:20.462 INFO:tasks.rados.rados.0.smithi038.stderr: 11: /lib64/libc.so.6(+0x8a3b2) [0x7f832088a3b2]
2025-08-06T00:51:20.462 INFO:tasks.rados.rados.0.smithi038.stderr: 12: /lib64/libc.so.6(+0x10f430) [0x7f832090f430]
</pre>

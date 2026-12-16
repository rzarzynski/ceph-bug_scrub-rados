/a/yuriw-2021-08-24_19:42:41-rados-wip-yuri8-testing-2021-08-24-0913-distro-basic-smithi/6356797

<pre>
2021-08-25T04:57:28.461 INFO:tasks.rados.rados.0.smithi059.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-7246-g8a835936/rpm/el8/BUILD/ceph-17.0.0-7246-g8a835936/src/test/osd/RadosModel.h: In function 'virtual void TierFlushOp::_finish(TestOp::CallbackInfo*)' thread 7f2e549c2700 time 2021-08-25T04:57:28.454940+0000
2021-08-25T04:57:28.461 INFO:tasks.rados.rados.0.smithi059.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-7246-g8a835936/rpm/el8/BUILD/ceph-17.0.0-7246-g8a835936/src/test/osd/RadosModel.h: 2966: FAILED ceph_assert(!context->check_oldest_snap_flushed(oid, snap))
2021-08-25T04:57:28.462 INFO:tasks.rados.rados.0.smithi059.stderr: ceph version 17.0.0-7246-g8a835936 (8a835936eb07308fee63a31be79a62c5b291a734) quincy (dev)
2021-08-25T04:57:28.462 INFO:tasks.rados.rados.0.smithi059.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x152) [0x7f2e5b2bdfe2]
2021-08-25T04:57:28.462 INFO:tasks.rados.rados.0.smithi059.stderr: 2: /usr/lib64/ceph/libceph-common.so.2(+0x284203) [0x7f2e5b2be203]
2021-08-25T04:57:28.462 INFO:tasks.rados.rados.0.smithi059.stderr: 3: (TierFlushOp::_finish(TestOp::CallbackInfo*)+0x23f) [0x55ec33c8ac9f]
2021-08-25T04:57:28.463 INFO:tasks.rados.rados.0.smithi059.stderr: 4: (write_callback(void*, void*)+0x1d) [0x55ec33caa6dd]
2021-08-25T04:57:28.463 INFO:tasks.rados.rados.0.smithi059.stderr: 5: /lib64/librados.so.2(+0xa9316) [0x7f2e5c75f316]
2021-08-25T04:57:28.463 INFO:tasks.rados.rados.0.smithi059.stderr: 6: /lib64/librados.so.2(+0xc40b5) [0x7f2e5c77a0b5]
2021-08-25T04:57:28.463 INFO:tasks.rados.rados.0.smithi059.stderr: 7: /lib64/librados.so.2(+0xc61a8) [0x7f2e5c77c1a8]
2021-08-25T04:57:28.463 INFO:tasks.rados.rados.0.smithi059.stderr: 8: /lib64/librados.so.2(+0xcb54a) [0x7f2e5c78154a]
2021-08-25T04:57:28.464 INFO:tasks.rados.rados.0.smithi059.stderr: 9: /lib64/libstdc++.so.6(+0xc2ba3) [0x7f2e59d7aba3]
2021-08-25T04:57:28.466 INFO:tasks.rados.rados.0.smithi059.stderr: 10: /lib64/libpthread.so.0(+0x814a) [0x7f2e5a93c14a]
</pre>

This assertion is resurfacing in Pacific runs. The last fix for this was tracked in #46323, but this test branch included that commit.

/a/yuriw-2022-06-07_19:48:58-rados-wip-yuri6-testing-2022-06-07-0955-pacific-distro-default-smithi/6866675
<pre><code class="text">
2022-06-08T07:38:36.286 INFO:tasks.rados.rados.0.smithi119.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/16.2.9-145-g2952934c/rpm/el8/BUILD/ceph-16.2.9-145-g2952934c/src/test/osd/RadosModel.h: In function 'virtual void ReadOp::_finish(TestOp::CallbackInfo*)' thread 7f97c77fe700 time 2022-06-08T07:38:36.286844+0000
2022-06-08T07:38:36.287 INFO:tasks.rados.rados.0.smithi119.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/16.2.9-145-g2952934c/rpm/el8/BUILD/ceph-16.2.9-145-g2952934c/src/test/osd/RadosModel.h: 1390: FAILED ceph_assert(version == old_value.version)
2022-06-08T07:38:36.287 INFO:tasks.rados.rados.0.smithi119.stderr: ceph version 16.2.9-145-g2952934c (2952934c7c4fcb498622b327471d60e95f0fd74f) pacific (stable)
2022-06-08T07:38:36.287 INFO:tasks.rados.rados.0.smithi119.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x158) [0x7f97daedcd48]
2022-06-08T07:38:36.287 INFO:tasks.rados.rados.0.smithi119.stderr: 2: /usr/lib64/ceph/libceph-common.so.2(+0x276f62) [0x7f97daedcf62]
2022-06-08T07:38:36.288 INFO:tasks.rados.rados.0.smithi119.stderr: 3: (ReadOp::_finish(TestOp::CallbackInfo*)+0x215) [0x55a7a8b02255]
2022-06-08T07:38:36.289 INFO:tasks.rados.rados.0.smithi119.stderr: 4: /lib64/librados.so.2(+0xa8566) [0x7f97e446a566]
2022-06-08T07:38:36.290 INFO:tasks.rados.rados.0.smithi119.stderr: 5: /lib64/librados.so.2(+0xc1805) [0x7f97e4483805]
2022-06-08T07:38:36.290 INFO:tasks.rados.rados.0.smithi119.stderr: 6: /lib64/librados.so.2(+0xc3762) [0x7f97e4485762]
2022-06-08T07:38:36.290 INFO:tasks.rados.rados.0.smithi119.stderr: 7: /lib64/librados.so.2(+0xc916a) [0x7f97e448b16a]
2022-06-08T07:38:36.290 INFO:tasks.rados.rados.0.smithi119.stderr: 8: /lib64/libstdc++.so.6(+0xc2ba3) [0x7f97d99a1ba3]
2022-06-08T07:38:36.291 INFO:tasks.rados.rados.0.smithi119.stderr: 9: /lib64/libpthread.so.0(+0x81ca) [0x7f97da5651ca]
2022-06-08T07:38:36.291 INFO:tasks.rados.rados.0.smithi119.stderr: 10: clone()
</code></pre>

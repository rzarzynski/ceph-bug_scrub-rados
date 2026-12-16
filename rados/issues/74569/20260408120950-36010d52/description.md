/a/yuriw-2026-01-23_21:16:01-rados-wip-yuri13-testing-2026-01-23-1852-reef-distro-default-trial/15594
<pre>
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr:2026-01-23T21:48:06.698+0000 7f9395c3d340 -1 /ceph/debs/Ubuntu/WORKDIR/ceph/src/msg/async/AsyncMessenger.cc: In function 'virtual AsyncMessenger::~AsyncMessenger()' thread 7f9395c3d340 time 2026-01-23T21:48:06.699092+0000
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr:/ceph/debs/Ubuntu/WORKDIR/ceph/src/msg/async/AsyncMessenger.cc: 316: FAILED ceph_assert(!did_bind)
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr:
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: ceph version 18.2.7-1049-g67534729 (67534729595fc5e1fa471476d13e9dc882025736) reef (stable)
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x11e) [0x7f93977e3389]
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: 2: /usr/lib/ceph/libceph-common.so.2(+0x32d546) [0x7f93977e3546]
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: 3: /usr/lib/ceph/libceph-common.so.2(+0x67506f) [0x7f9397b2b06f]
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: 4: (AsyncMessenger::~AsyncMessenger()+0xd) [0x7f9397b2b07d]
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: 5: (MessengerTest::TearDown()+0x123) [0x555a90695983]
2026-01-23T21:48:06.759 INFO:teuthology.orchestra.run.trial089.stderr: 6: (void testing::internal::HandleExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*)+0x8f) [0x555a906ee6af]
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 7: (testing::TestInfo::Run()+0x135) [0x555a906e2775]
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 8: (testing::TestSuite::Run()+0xc9) [0x555a906e2d19]
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 9: (testing::internal::UnitTestImpl::RunAllTests()+0x47f) [0x555a906e333f]
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 10: (bool testing::internal::HandleExceptionsInMethodIfSupported<testing::internal::UnitTestImpl, bool>(testing::internal::UnitTestImpl*, bool (testing::internal::UnitTestImpl::*)(), char const*)+0x87) [0x555a906eec77]
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 11: (testing::UnitTest::Run()+0xa1) [0x555a906e2841]
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 12: main()
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 13: __libc_start_main()
2026-01-23T21:48:06.760 INFO:teuthology.orchestra.run.trial089.stderr: 14: _start()
</pre>

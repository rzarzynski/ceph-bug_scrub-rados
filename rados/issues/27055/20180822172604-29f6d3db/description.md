<pre>
2018-08-22T01:57:53.717 INFO:teuthology.orchestra.run.smithi109.stderr:/build/ceph-13.2.1-103-g4769adc/src/test/objectstore/store_test.cc: In function 'void SyntheticWorkloadState::stat()' thread 7fc487478a00 time 2018-08-22 01:57:53.720432
2018-08-22T01:57:53.717 INFO:teuthology.orchestra.run.smithi109.stderr:/build/ceph-13.2.1-103-g4769adc/src/test/objectstore/store_test.cc: 4217: FAILED assert((uint64_t)buf.st_size == expected)
2018-08-22T01:57:53.717 INFO:teuthology.orchestra.run.smithi109.stderr: ceph version 13.2.1-103-g4769adc (4769adcf90e25342eb1a80ae46aabbb069c05446) mimic (stable)
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x102) [0x7fc47d580f32]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 2: (()+0x26c0f7) [0x7fc47d5810f7]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 3: (SyntheticWorkloadState::stat()+0x55b) [0x5571c2b9927b]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 4: (StoreTest::doSyntheticTest(int, unsigned long, unsigned long, unsigned long)+0x978) [0x5571c2b30b08]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 5: (void testing::internal::HandleExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*)+0x77) [0x5571c2de4d17]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 6: (testing::Test::Run()+0xba) [0x5571c2dd95ba]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 7: (testing::TestInfo::Run()+0xaf) [0x5571c2dd969f]
2018-08-22T01:57:53.718 INFO:teuthology.orchestra.run.smithi109.stderr: 8: (testing::TestCase::Run()+0xb5) [0x5571c2dd97d5]
2018-08-22T01:57:53.719 INFO:teuthology.orchestra.run.smithi109.stderr: 9: (testing::internal::UnitTestImpl::RunAllTests()+0x468) [0x5571c2dd9cc8]
2018-08-22T01:57:53.719 INFO:teuthology.orchestra.run.smithi109.stderr: 10: (bool testing::internal::HandleExceptionsInMethodIfSupported<testing::internal::UnitTestImpl, bool>(testing::internal::UnitTestImpl*, bool (testing::internal::UnitTestImpl::*)(), char const*)+0x77) [0x5571c2de51d7]
2018-08-22T01:57:53.719 INFO:teuthology.orchestra.run.smithi109.stderr: 11: (testing::UnitTest::Run()+0x5d) [0x5571c2dd9e4d]
2018-08-22T01:57:53.719 INFO:teuthology.orchestra.run.smithi109.stderr: 12: (main()+0x7ed) [0x5571c2a1f29d]
2018-08-22T01:57:53.719 INFO:teuthology.orchestra.run.smithi109.stderr: 13: (__libc_start_main()+0xe7) [0x7fc47c0a0b97]
2018-08-22T01:57:53.719 INFO:teuthology.orchestra.run.smithi109.stderr: 14: (_start()+0x2a) [0x5571c2ae291a]
<pre>

/a/yuriw-2018-08-21_23:27:39-rados-wip-yuri5-testing-2018-08-21-2033-mimic-distro-basic-smithi/2933824/

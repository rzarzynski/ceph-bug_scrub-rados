<pre>
2017-01-31T16:48:44.440 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list: [ RUN      ] LibRadosList.EnumerateObjects
2017-01-31T16:48:44.440 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list: /mnt/jenkins/workspace/ceph-dev-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/huge/release/11.1.0-7125-g0e13e4a/rpm/el7/BUILD/ceph-11.1.0-7125-g0e13e4a/src/test/librados/list.c
c:686: Failure
2017-01-31T16:48:44.441 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list: Value of: err_str.empty()
2017-01-31T16:48:44.441 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:   Actual: false
2017-01-31T16:48:44.441 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list: Expected: true
2017-01-31T16:48:44.441 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list: *** Caught signal (Segmentation fault) **
2017-01-31T16:48:44.441 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  in thread 7f188ec4b740 thread_name:ceph_test_rados
2017-01-31T16:48:44.441 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  ceph version 11.1.0-7125-g0e13e4a (0e13e4a847207504de1fbf0df380cf1977d9da48)
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  1: (()+0x10ef0f) [0x7f188ed76f0f]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  2: (()+0xf370) [0x7f188e839370]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  3: (Objecter::list_nobjects(Objecter::NListContext*, Context*)+0x3b) [0x7f188edd582b]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  4: (librados::IoCtxImpl::nlist(Objecter::NListContext*, int)+0x115) [0x7f188ed43655]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  5: (rados_nobjects_list_next()+0x15d) [0x7f188ed1572d]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  6: (RadosTestNS::cleanup_all_objects(void*)+0x195) [0x7f188edad885]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  7: (RadosTestNS::TearDown()+0xd) [0x7f188edadc0d]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  8: (void testing::internal::HandleExceptionsInMethodIfSupported<testing::Test, void>(testing::Test*, void (testing::Test::*)(), char const*)+0x43) [0x7f188ed9d663]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  9: (testing::Test::Run()+0x80) [0x7f188ed90090]
2017-01-31T16:48:44.442 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  10: (testing::TestInfo::Run()+0x9e) [0x7f188ed9016e]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  11: (testing::TestCase::Run()+0xa5) [0x7f188ed90275]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  12: (testing::internal::UnitTestImpl::RunAllTests()+0x278) [0x7f188ed90558]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  13: (testing::UnitTest::Run()+0x68) [0x7f188ed90828]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  14: (main()+0x124) [0x7f188ecea8e4]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  15: (__libc_start_main()+0xf5) [0x7f1883707b35]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  16: (()+0x84549) [0x7f188ecec549]
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list: 2017-01-31 16:48:44.440061 7f188ec4b740 -1 *** Caught signal (Segmentation fault) **
2017-01-31T16:48:44.443 INFO:tasks.workunit.client.0.smithi136.stdout:                 api_list:  in thread 7f188ec4b740 thread_name:ceph_test_rados

</pre>
/a/sage-2017-01-31_15:07:52-rados:verify-master---basic-smithi/769613

test was under valgrind.. maybe timing?

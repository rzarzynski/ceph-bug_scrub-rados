/a/skanta-2026-05-08_15:13:51-rados-wip-bharath12-testing-2026-05-08-0859-squid-distro-default-trial/199305/

Test Description:
rados/monthrash/{ceph clusters/9-mons mon_election/connectivity msgr-failures/few msgr/async objectstore/bluestore-hybrid rados supported-random-distro$/{centos_latest} thrashers/force-sync-many workloads/rados_api_tests} 

Teuthology Log:

<pre>
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [       OK ] LibRadosIo.XattrIter (2 ms)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [----------] 14 tests from LibRadosIo (119 ms total)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [----------] 10 tests from LibRadosIoEC
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:171: Failure
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   ""
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   create_one_ec_pool(pool_name, &s_cluster)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: "rados_mon_command osd pool create failed with error -22"
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.SimpleWrite
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.SimpleWrite (0 ms)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.RoundTrip
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.RoundTrip (0 ms)
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.OverlappingWriteRoundTrip
2026-05-08T15:50:58.478 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.497 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.OverlappingWriteRoundTrip (0 ms)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.WriteFullRoundTrip
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.WriteFullRoundTrip (0 ms)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.AppendRoundTrip
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.AppendRoundTrip (0 ms)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.TruncTest
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.TruncTest (0 ms)
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.RemoveTest
2026-05-08T15:50:58.498 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.RemoveTest (0 ms)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.XattrsRoundTrip
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.XattrsRoundTrip (0 ms)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.RmXattr
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.RmXattr (0 ms)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [ RUN      ] LibRadosIoEC.XattrIter
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: /ceph/rpmbuild/BUILD/ceph-19.2.3-838-g29958bd1/src/test/librados/TestCase.cc:184: Failure
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: Expected equality of these values:
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   0
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:   rados_ioctx_create(cluster, pool_name.c_str(), &ioctx)
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io:     Which is: -107
2026-05-08T15:50:58.499 INFO:tasks.workunit.client.0.trial095.stdout:                   api_io: [  FAILED  ] LibRadosIoEC.XattrIter (0 ms)
2026-05-08T15:50:58.503 INFO:tasks.workunit.client.0.trial095.stderr:bash: line 1: 45688 Segmentation fault      (core dumped) ceph_test_rados_api_io --gtest_output=xml:/home/ubuntu/cephtest/archive/unit_test_xml_report/api_io.xml 2>&1
2026-05-08T15:50:58.503 INFO:tasks.workunit.client.0.trial095.stderr:     45689 Done                    | tee ceph_test_rados_api_io.log
2026-05-08T15:50:58.503 INFO:tasks.workunit.client.0.trial095.stderr:     45690 Done                    | sed "s/^/                   api_io: /"
2026-05-08T15:50:59.927 INFO:tasks.workunit.client.0.trial095.stdout:******

</pre>

The backtrace from the core dump shows SIGSEGV during teardown phase:
<pre>

(gdb) bt
#0  0x00007f7f48e8e5d4 in ?? ()
#1  0x00007f7f4a289a84 in ?? ()
#2  0x0000000000003b30 in ?? ()
#3  0x00007f7f49340c00 in std::__cxx11::basic_stringbuf<char, std::char_traits<char>, std::allocator<char> >::overflow (this=0x55a7697bae40, __c=0)
    at /usr/src/debug/gcc-11.5.0-14.el9.x86_64/obj-x86_64-redhat-linux/x86_64-redhat-linux/libstdc++-v3/include/bits/sstream.tcc:138
#4  0x000055a768533a0f in destroy_one_ec_pool(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, void**) ()
#5  0x000055a768532b46 in RadosTestEC::TearDownTestCase() ()
#6  0x000055a76853693c in void testing::internal::HandleExceptionsInMethodIfSupported<testing::TestSuite, void>(testing::TestSuite*, void (testing::TestSuite::*)(), char const*) [clone .constprop.0] ()
#7  0x000055a768520a07 in testing::TestSuite::Run() [clone .part.0] ()
#8  0x000055a768513ba6 in testing::internal::UnitTestImpl::RunAllTests() ()
#9  0x000055a768512358 in testing::UnitTest::Run() ()
#10 0x000055a7684de3fd in main ()

</pre>

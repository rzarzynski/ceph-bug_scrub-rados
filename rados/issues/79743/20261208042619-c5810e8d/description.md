/a/yuriw-2026-08-19_23:14:34-rados-wip-yuri3-testing-20260819.151734-tentacle-distro-default-trial/495072

<pre>
2026-08-20T09:44:22.516 INFO:teuthology.orchestra.run.trial143.stdout:op_tracker tracking is not enabled now, so no ops are tracked currently, even those get stuck. Please enable "osd_enable_op_tracker", and the tracker will start to track new ops received afterwards.
2026-08-20T09:44:22.526 DEBUG:teuthology.orchestra.run.trial143:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.10.asok dump_historic_ops
2026-08-20T09:44:22.562 INFO:tasks.ceph.osd.1.trial122.stderr:/ceph/rpmbuild/BUILD/ceph-20.2.3-18-gb5117053/src/osd/PGLog.h: In function 'static void PGLog::read_log_and_missing(ceph::common::CephContext*, ObjectStore*, ObjectStore::CollectionHandle&, ghobject_t, const pg_info_t&, IndexedLog&, missing_type&, std::ostringstream&, bool, bool, bool*, const DoutPrefixProvider*, std::set<std::__cxx11::basic_string<char> >*, bool) [with missing_type = pg_missing_set<true>; ObjectStore::CollectionHandle = boost::intrusive_ptr<ObjectStore::CollectionImpl>; std::ostringstream = std::__cxx11::basic_ostringstream<char>]' thread 7f1c0184e900 time 2026-08-20T09:44:22.563067+0000
2026-08-20T09:44:22.563 INFO:tasks.ceph.osd.1.trial122.stderr:/ceph/rpmbuild/BUILD/ceph-20.2.3-18-gb5117053/src/osd/PGLog.h: 1756: FAILED ceph_assert(miter == missing.get_items().end() || (miter->second.need == i->version && miter->second.have == eversion_t()))
2026-08-20T09:44:22.563 INFO:tasks.ceph.osd.1.trial122.stderr: ceph version 20.2.3-18-gb5117053 (b51170531e3c3c61bef01943c353483c03c21679) tentacle (stable - RelWithDebInfo)
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x11f) [0x5556c18d515f]
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 2: ceph-osd(+0x2e6966) [0x5556c1804966]
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 3: (OSD::load_pgs()+0x713) [0x5556c1adae43]
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 4: (OSD::init()+0x27bf) [0x5556c1adec8f]
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 5: main()
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 6: /lib64/libc.so.6(+0x2a58e) [0x7f1c01e5258e]
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 7: __libc_start_main()
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr: 8: _start()
2026-08-20T09:44:22.564 INFO:tasks.ceph.osd.1.trial122.stderr:2026-08-20T09:44:22.562+0000 7f1c0184e900 -1 /ceph/rpmbuild/BUILD/ceph-20.2.3-18-gb5117053/src/osd/PGLog.h: In function 'static void PGLog::read_log_and_missing(ceph::common::CephContext*, ObjectStore*, ObjectStore::CollectionHandle&, ghobject_t, const pg_info_t&, IndexedLog&, missing_type&, std::ostringstream&, bool, bool, bool*, const DoutPrefixProvider*, std::set<std::__cxx11::basic_string<char> >*, bool) [with missing_type = pg_missing_set<true>; ObjectStore::CollectionHandle = boost::intrusive_ptr<ObjectStore::CollectionImpl>; std::ostringstream = std::__cxx11::basic_ostringstream<char>]' thread 7f1c0184e900 time 2026-08-20T09:44:22.563067+0000
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr:/ceph/rpmbuild/BUILD/ceph-20.2.3-18-gb5117053/src/osd/PGLog.h: 1756: FAILED ceph_assert(miter == missing.get_items().end() || (miter->second.need == i->version && miter->second.have == eversion_t()))
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr:
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: ceph version 20.2.3-18-gb5117053 (b51170531e3c3c61bef01943c353483c03c21679) tentacle (stable - RelWithDebInfo)
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x11f) [0x5556c18d515f]
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 2: ceph-osd(+0x2e6966) [0x5556c1804966]
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 3: (OSD::load_pgs()+0x713) [0x5556c1adae43]
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 4: (OSD::init()+0x27bf) [0x5556c1adec8f]
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 5: main()
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 6: /lib64/libc.so.6(+0x2a58e) [0x7f1c01e5258e]
2026-08-20T09:44:22.565 INFO:tasks.ceph.osd.1.trial122.stderr: 7: __libc_start_main()
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 8: _start()
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr:
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr:*** Caught signal (Aborted) **
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: in thread 7f1c0184e900 thread_name:ceph-osd
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: ceph version 20.2.3-18-gb5117053 (b51170531e3c3c61bef01943c353483c03c21679) tentacle (stable - RelWithDebInfo)
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 1: /lib64/libc.so.6(+0x41000) [0x7f1c01e69000]
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 2: /lib64/libc.so.6(+0x96f8c) [0x7f1c01ebef8c]
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 3: gsignal()
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 4: abort()
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 5: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x17a) [0x5556c18d51ba]
2026-08-20T09:44:22.566 INFO:tasks.ceph.osd.1.trial122.stderr: 6: ceph-osd(+0x2e6966) [0x5556c1804966]
2026-08-20T09:44:22.567 INFO:tasks.ceph.osd.1.trial122.stderr: 7: (OSD::load_pgs()+0x713) [0x5556c1adae43]
2026-08-20T09:44:22.567 INFO:tasks.ceph.osd.1.trial122.stderr: 8: (OSD::init()+0x27bf) [0x5556c1adec8f]
2026-08-20T09:44:22.567 INFO:tasks.ceph.osd.1.trial122.stderr: 9: main()
2026-08-20T09:44:22.567 INFO:tasks.ceph.osd.1.trial122.stderr: 10: /lib64/libc.so.6(+0x2a58e) [0x7f1c01e5258e]
2026-08-20T09:44:22.567 INFO:tasks.ceph.osd.1.trial122.stderr: 11: __libc_start_main()
2026-08-20T09:44:22.567 INFO:tasks.ceph.osd.1.trial122.stderr: 12: _start()
2026-08-20T09:44:22.568 INFO:tasks.ceph.osd.1.trial122.stderr:2026-08-20T09:44:22.563+0000 7f1c0184e900 -1 *** Caught signal (Aborted) **
2026-08-20T09:44:22.568 INFO:tasks.ceph.osd.1.trial122.stderr: in thread 7f1c0184e900 thread_name:ceph-osd
2026-08-20T09:44:22.568 INFO:tasks.ceph.osd.1.trial122.stderr:

</pre>

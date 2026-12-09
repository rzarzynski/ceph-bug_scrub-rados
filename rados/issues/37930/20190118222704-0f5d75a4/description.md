@2019-01-15T11:29:05.078 INFO:tasks.ceph.osd.1.smithi055.stderr:2019-01-15 11:29:05.069 7f35017d1700 -1 osd.1 pg_epoch: 67 pg[2.0s1( v 66'467 (53'142,66'467] local-lis/
les=61/62 n=467 ec=19/19 lis/c 61/37 les/c/f 62/38/0 60/67/67) [7,1,3,0]p7(0) r=1 lpr=67 pi=[37,67)/1 crt=66'466 lcod 66'465 unknown NOTIFY mbc={}] on_flushed: object
2:2ef19942:::smithi05540155-2858:head obc still alive/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DI
ST/centos7/MACHINE_SIZE/huge/release/14.0.1-2573-g18463ac/rpm/el7/BUILD/ceph-14.0.1-2573-g18463ac/src/osd/PrimaryLogPG.cc: In function 'virtual void PrimaryLogPG::on_f
lushed()' thread 7f35017d1700 time 2019-01-15 11:29:05.069813
2019-01-15T11:29:05.078 INFO:tasks.ceph.osd.1.smithi055.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/
centos7/DIST/centos7/MACHINE_SIZE/huge/release/14.0.1-2573-g18463ac/rpm/el7/BUILD/ceph-14.0.1-2573-g18463ac/src/osd/PrimaryLogPG.cc: 11997: FAILED ceph_assert(object_c
ontexts.empty())
2019-01-15T11:29:05.078 INFO:tasks.ceph.osd.1.smithi055.stderr: ceph version 14.0.1-2573-g18463ac (18463acb985d6e10f9c5a0b5d0e2f1ee1a903d94) nautilus (dev)
2019-01-15T11:29:05.079 INFO:tasks.ceph.osd.1.smithi055.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x14a) [0x558b21416240]
2019-01-15T11:29:05.079 INFO:tasks.ceph.osd.1.smithi055.stderr: 2: (ceph::__ceph_assertf_fail(char const*, char const*, int, char const*, char const*, ...)+0) [0x558b2
141640e]
2019-01-15T11:29:05.079 INFO:tasks.ceph.osd.1.smithi055.stderr: 3: (()+0x6f2b9d) [0x558b216bdb9d]
2019-01-15T11:29:05.079 INFO:tasks.ceph.osd.1.smithi055.stderr: 4: (std::_Sp_counted_ptr_inplace<FlushState, std::allocator<FlushState>, (__gnu_cxx::_Lock_policy)2>::_
M_dispose()+0x79) [0x558b2165bcc9]
2019-01-15T11:29:05.080 INFO:tasks.ceph.osd.1.smithi055.stderr: 5: (()+0x5c9fd6) [0x558b21594fd6]
2019-01-15T11:29:05.081 INFO:tasks.ceph.osd.1.smithi055.stderr: 6: (ContainerContext<std::shared_ptr<FlushState> >::~ContainerContext()+0x20) [0x558b21641210]
2019-01-15T11:29:05.081 INFO:tasks.ceph.osd.1.smithi055.stderr: 7: (Finisher::finisher_thread_entry()+0x156) [0x558b21b31ef6]
2019-01-15T11:29:05.081 INFO:tasks.ceph.osd.1.smithi055.stderr: 8: (()+0x7e25) [0x7f3518343e25]
2019-01-15T11:29:05.081 INFO:tasks.ceph.osd.1.smithi055.stderr: 9: (clone()+0x6d) [0x7f351720cbad]@


http://pulpito.ceph.com/xxg-2019-01-15_10:03:49-rados-wip-xxg-testing-distro-basic-smithi/3465272/

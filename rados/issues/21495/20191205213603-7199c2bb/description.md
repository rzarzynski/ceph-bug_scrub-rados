<pre>
     0> 2017-09-20 20:00:41.257323 7f7a426b5700 -1 /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/huge/release/12.2.0-256-g5bb40ae/rpm/el7/BUILD/ceph-12.2.0-256-g5bb40ae/src/osd/OSD.cc: In function 'void OSDService::mark_split_in_progress(spg_t, const std::set<spg_t>&)' thread 7f7a426b5700 time 2017-09-20 20:00:41.254291
/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/huge/release/12.2.0-256-g5bb40ae/rpm/el7/BUILD/ceph-12.2.0-256-g5bb40ae/src/osd/OSD.cc: 346: FAILED assert(piter != rev_pending_splits.end())

 ceph version 12.2.0-256-g5bb40ae (5bb40ae6bba8fed4203311fad6652ce80d802e05) luminous (stable)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x110) [0x56045dba6f20]
 2: (OSDService::mark_split_in_progress(spg_t, std::set<spg_t, std::less<spg_t>, std::allocator<spg_t> > const&)+0x33c) [0x56045d609cac]
 3: (OSD::advance_pg(unsigned int, PG*, ThreadPool::TPHandle&, PG::RecoveryCtx*, std::set<boost::intrusive_ptr<PG>, std::less<boost::intrusive_ptr<PG> >, std::allocator<boost::intrusive_ptr<PG> > >*)+0x42f) [0x56045d6330af]
 4: (OSD::process_peering_events(std::list<PG*, std::allocator<PG*> > const&, ThreadPool::TPHandle&)+0x173) [0x56045d6339e3]
 5: (OSD::PeeringWQ::_process(std::list<PG*, std::allocator<PG*> > const&, ThreadPool::TPHandle&)+0x17) [0x56045d694e97]
 6: (ThreadPool::worker(ThreadPool::WorkThread*)+0xa8e) [0x56045dbadb0e]
 7: (ThreadPool::WorkThread::entry()+0x10) [0x56045dbae9f0]
 8: (()+0x7e25) [0x7f7a5ff58e25]
</pre>
/a/yuriw-2017-09-20_19:26:02-rados-wip-yuri-testing4-2017-09-20-distro-basic-smithi/1652782

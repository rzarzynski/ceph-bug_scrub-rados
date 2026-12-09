/a/yuriw-2025-02-19_00:50:37-rados-wip-yuri5-testing-2025-02-18-1219-distro-default-smithi/8139014

<pre>
    -5> 2025-02-19T14:47:25.528+0000 7f9ebadf4640  1 mClockScheduler: set_osd_capacity_params_from_config: osd_bandwidth_cost_per_io: 139351.16 bytes/io, osd_bandwidth_capacity_per_shard 157286400.00 bytes/second
    -4> 2025-02-19T14:47:25.528+0000 7f9eaa2c6640 20 bluestore(/var/lib/ceph/osd/ceph-1).collection(meta 0x55988702a5a0)  r -2 v.len 0
    -3> 2025-02-19T14:47:25.528+0000 7f9eaa2c6640 10 bluestore(/var/lib/ceph/osd/ceph-1) read meta #-1:a30ee935:::osdmap.167:0# 0x0~0 = -2
    -2> 2025-02-19T14:47:25.528+0000 7f9eaa2c6640 -1 osd.1 168 failed to load OSD map for epoch 167, got 0 bytes
    -1> 2025-02-19T14:47:25.530+0000 7f9eaa2c6640 -1 /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/19.3.0-7685-gecacb6d0/rpm/el9/BUILD/ceph-19.3.0-7685-gecacb6d0/src/osd/OSD.h: In function 'OSDMapRef OSDService::get_map(epoch_t)' thread 7f9eaa2c6640 time 2025-02-19T14:47:25.530216+0000
/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/19.3.0-7685-gecacb6d0/rpm/el9/BUILD/ceph-19.3.0-7685-gecacb6d0/src/osd/OSD.h: 690: FAILED ceph_assert(ret)

 ceph version 19.3.0-7685-gecacb6d0 (ecacb6d0381952a36d0395b66cf59cb44c6db249) squid (dev)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x113) [0x55988372eb37]
 2: ceph-osd(+0x40fcee) [0x55988372ecee]
 3: ceph-osd(+0x392110) [0x5598836b1110]
 4: (OSDShard::prime_merges(std::shared_ptr<OSDMap const> const&, std::set<std::pair<spg_t, unsigned int>, std::less<std::pair<spg_t, unsigned int> >, std::allocator<std::pair<spg_t, unsigned int> > >*)+0x808) [0x5598838e2068]
 5: (OSD::consume_map()+0x33c) [0x5598838ebf1c]
 6: (OSD::_committed_osd_maps(unsigned int, unsigned int, MOSDMap*)+0x555) [0x5598838cf085]
 7: ceph-osd(+0x5b1c9b) [0x5598838d0c9b]
 8: ceph-osd(+0x508cfd) [0x559883827cfd]
 9: (Finisher::finisher_thread_entry()+0x17d) [0x559883e1eafd]
 10: /lib64/libc.so.6(+0x8a3b2) [0x7f9ebf28a3b2]
 11: /lib64/libc.so.6(+0x10f430) [0x7f9ebf30f430]

     0> 2025-02-19T14:47:25.532+0000 7f9eaa2c6640 -1 *** Caught signal (Aborted) **
 in thread 7f9eaa2c6640 thread_name:cfin
</pre>

/home/teuthworker/archive/yuriw-2022-06-02_14:44:32-rados-wip-yuri4-testing-2022-06-01-1350-pacific-distro-default-smithi/6860424

<pre><code class="text">
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mon-smithi164[128780]: cluster 2022-06-02T15:14:56.466796+0000 mon.smithi164 (mon.0) 57 : cluster [DBG] fsmap foofs:1/1 {0=foofs.smithi164.qwapgi=up:replay} 1 up:standby
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mon-smithi164[128780]: cluster 2022-06-02T15:14:56.532382+0000 mgr.smithi164.rbnrxa (mgr.14746) 35 : cluster [DBG] pgmap v24: 129 pgs: 129 active+clean; 313 MiB data, 2.6 GiB used, 713 GiB / 715 GiB avail; 15 MiB/s rd, 5 op/s
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]: /home/jenkins-build/build/workspace/ceph-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/16.2.4/rpm/el8/BUILD/ceph-16.2.4/src/include/cephfs/metrics/Types.h: In function 'std::ostream& operator<<(std::ostream&, const ClientMetricType&)' thread 7f72adfca700 time 2022-06-02T15:14:57.751388+0000
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]: /home/jenkins-build/build/workspace/ceph-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/16.2.4/rpm/el8/BUILD/ceph-16.2.4/src/include/cephfs/metrics/Types.h: 56: ceph_abort_msg("abort() called")
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  ceph version 16.2.4 (3cbe25cde3cfa028984618ad32de9edc4c1eaed0) pacific (stable)
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xe5) [0x7f72b6a19cdc]
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  2: (operator<<(std::ostream&, ClientMetricType const&)+0x10e) [0x7f72b6c9e42e]
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  3: (MClientMetrics::print(std::ostream&) const+0x1a1) [0x7f72b6c9e601]
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  4: (DispatchQueue::entry()+0x1be2) [0x7f72b6c54492]
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  5: (DispatchQueue::DispatchThread::entry()+0x11) [0x7f72b6d03b71]
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  6: /lib64/libpthread.so.0(+0x814a) [0x7f72b57bb14a]
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  7: clone()
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]: *** Caught signal (Aborted) **
Jun 02 15:14:57 smithi164 ceph-75a9d744-e285-11ec-be41-001a4aab830c-mds.foofs.smithi164.qwapgi[117400]:  in thread 7f72adfca700 thread_name:ms_dispatch

</code></pre>

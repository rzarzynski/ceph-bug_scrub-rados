description: rados/thrash-erasure-code/{ceph clusters/{fixed-4} ec_optimizations/ec_optimizations_on
    fast/fast mon_election/classic msgr-failures/osd-dispatch-delay objectstore/{bluestore/{alloc$/{avl}
    base mem$/{normal-1} onode-segment$/{none} write$/{random/{compr$/{yes$/{snappy}}
    random}}}} rados recovery-overrides/{more-active-recovery} supported-random-distro$/{centos_latest}
    thrashers/default thrashosds-health workloads/ec-rados-plugin=jerasure-k=8-m=6-crush}

/a/teuthology-2025-09-21_20:00:25-rados-main-distro-default-smithi/8513319
<pre>
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr:/home/jenkins-build/build/workspace/ceph-dev-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/20.3.0-3186-g12208e07/rpm/el9/BUILD/ceph-20.3.0-3186-g12208e07/src/osd/MissingLoc.h: 242: FAILED ceph_assert(0 == "unexpected need for missing item")
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr:
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: ceph version 20.3.0-3186-g12208e07 (12208e072faa66b12f712bc07f4245801ee9ebdb) tentacle (dev - RelWithDebInfo)
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x124) [0x5620435be951]
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 2: ceph-osd(+0x41b85d) [0x56204355985d]
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 3: (PeeringState::activate(ceph::os::Transaction&, unsigned int, PeeringCtxWrapper&)+0x12bf) [0x562043a54b4f]
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 4: (PeeringState::Active::Active(boost::statechart::state<PeeringState::Active, PeeringState::Primary, PeeringState::Activating, (boost::statechart::history_mode)0>::my_context)+0x268) [0x562043a81bf8]
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 5: ceph-osd(+0x140aeeb) [0x562044548eeb]
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 6: ceph-osd(+0x94f525) [0x562043a8d525]
2025-09-21T20:50:22.888 INFO:tasks.ceph.osd.3.smithi142.stderr: 7: ceph-osd(+0x6ed510) [0x56204382b510]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 8: (PeeringState::activate_map(PeeringCtx&)+0xf0) [0x562043a41520]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 9: (PG::handle_activate_map(PeeringCtx&, unsigned int)+0x51) [0x56204383c3e1]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 10: (OSD::advance_pg(unsigned int, PG*, ThreadPool::TPHandle&, PeeringCtx&)+0x875) [0x5620437b4cf5]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 11: (OSD::dequeue_peering_evt(OSDShard*, PG*, std::shared_ptr<PGPeeringEvent>, ThreadPool::TPHandle&)+0x267) [0x5620437c00b7]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 12: (ceph::osd::scheduler::PGPeeringItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x52) [0x562043a2c1a2]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 13: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0x8bc) [0x5620437d60cc]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 14: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x23a) [0x562043d1c94a]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 15: ceph-osd(+0xbdef04) [0x562043d1cf04]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 16: /lib64/libc.so.6(+0x8a3b2) [0x7fcba868a3b2]
2025-09-21T20:50:22.889 INFO:tasks.ceph.osd.3.smithi142.stderr: 17: /lib64/libc.so.6(+0x10f430) [0x7fcba870f430]
</pre>

Another case: /a/skanta-2025-09-18_23:59:11-rados-wip-bharath4-testing-2025-09-18-1250-distro-default-smithi/8511020

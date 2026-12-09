<pre>
2019-04-04T01:31:20.003 INFO:tasks.ceph.osd.3.smithi089.stderr:osd/PG.cc: 5935: FAILED assert(0 == "we got a bad state machine event")
2019-04-04T01:31:20.003 INFO:tasks.ceph.osd.3.smithi089.stderr: ceph version 10.2.11-12-g44538b3 (44538b38d1dcd39a635c6b36ba98bbc3ab51002a)
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x80) [0x558d04923250]
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 2: (PG::RecoveryState::Crashed::Crashed(boost::statechart::state<PG::RecoveryState::Crashed, PG::RecoveryState::RecoveryMachine, boost::mpl::list<mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na>, (boost::statechart::history_mode)0>::my_context)+0xc7) [0x558d04286757]
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 3: (()+0x4e90c6) [0x558d042c10c6]
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 4: (boost::statechart::simple_state<PG::RecoveryState::ReplicaActive, PG::RecoveryState::Started, PG::RecoveryState::RepNotRecovering, (boost::statechart::history_mode)0>::react_impl(boost::statechart::event_base const&, void const*)+0x2d6) [0x558d042f0de6]
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 5: (boost::statechart::simple_state<PG::RecoveryState::RepNotRecovering, PG::RecoveryState::ReplicaActive, boost::mpl::list<mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na>, (boost::statechart::history_mode)0>::react_impl(boost::statechart::event_base const&, void const*)+0xb7) [0x558d042f1c87]
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 6: (boost::statechart::state_machine<PG::RecoveryState::RecoveryMachine, PG::RecoveryState::Initial, std::allocator<void>, boost::statechart::null_exception_translator>::process_event(boost::statechart::event_base const&)+0x69) [0x558d042d1159]
2019-04-04T01:31:20.004 INFO:tasks.ceph.osd.3.smithi089.stderr: 7: (PG::handle_peering_event(std::shared_ptr<PG::CephPeeringEvt>, PG::RecoveryCtx*)+0x395) [0x558d042a4bd5]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: 8: (OSD::process_peering_events(std::__cxx11::list<PG*, std::allocator<PG*> > const&, ThreadPool::TPHandle&)+0x2d4) [0x558d041ed994]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: 9: (ThreadPool::BatchWorkQueue<PG>::_void_process(void*, ThreadPool::TPHandle&)+0x25) [0x558d042368e5]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: 10: (ThreadPool::worker(ThreadPool::WorkThread*)+0xdb1) [0x558d04915421]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: 11: (ThreadPool::WorkThread::entry()+0x10) [0x558d04916520]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: 12: (()+0x76ba) [0x7efe43d836ba]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: 13: (clone()+0x6d) [0x7efe41dfb41d]
2019-04-04T01:31:20.005 INFO:tasks.ceph.osd.3.smithi089.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
</pre>

/a/yuriw-2019-04-04_00:00:53-rados-luminous-distro-basic-smithi/3806075/

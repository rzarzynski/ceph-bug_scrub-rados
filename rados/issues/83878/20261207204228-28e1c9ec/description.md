Description of problem:
Primary OSD aborts when a mgr-originated RequestScrub(shallow) is delivered to a PG whose PeeringState is still in Reset after the OSD process was killed and restarted while nodown/noup were set (so the PG remains mapped to that OSD).
This failure mode was first identified via a formal P-language model of the PeeringState machine (RequestScrub / related mgr events while in Reset → Crashed), then confirmed on a live Tentacle cluster.
Primary OSD aborts when a mgr-originated SetForceRecovery,SetForceBackfill peering event is delivered to a PG whose PeeringState is still in Reset after the primary OSD was killed and restarted under nodown/noup, with the PG already undersized/degraded (replica down).
<pre><code class="yaml">

[root@ceph35 ~]# ceph crash info 2026-10-30T01:15:26.467168Z_16d013c2-2223-4cf3-8a96-735e4f040d7b
{
    "assert_condition": "abort",
    "assert_file": "/builddir/build/BUILD/ceph-20.2.1/src/osd/PeeringState.cc",
    "assert_func": "PeeringState::Crashed::Crashed(boost::statechart::state<PeeringState::Crashed, PeeringState::PeeringMachine>::my_context)",
    "assert_line": 5149,
    "assert_msg": "/builddir/build/BUILD/ceph-20.2.1/src/osd/PeeringState.cc: In function 'PeeringState::Crashed::Crashed(boost::statechart::state<PeeringState::Crashed, PeeringState::PeeringMachine>::my_context)' thread 7f97e9d2c640 time 2026-10-30T01:15:26.462775+0000\n/builddir/build/BUILD/ceph-20.2.1/src/osd/PeeringState.cc: 5149: ceph_abort_msg(\"we got a bad state machine event\")\n",
    "assert_thread_name": "tp_osd_tp",
    "backtrace": [
        "/lib64/libc.so.6(+0x3fb30) [0x7f9808705b30]",
        "/lib64/libc.so.6(+0x8d38c) [0x7f980875338c]",
        "raise()",
        "abort()",
        "(ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0x179) [0x556ef47a119c]",
        "(PeeringState::Crashed::Crashed(boost::statechart::state<PeeringState::Crashed, PeeringState::PeeringMachine, boost::mpl::list<mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na>, (boost::statechart::history_mode)0>::my_context)+0xd1) [0x556ef4c340e1]",
        "/usr/bin/ceph-osd(+0x94fc87) [0x556ef4c6fc87]",
        "(PG::do_peering_event(std::shared_ptr<PGPeeringEvent>, PeeringCtx&)+0x170) [0x556ef4a0e0a0]",
        "(OSD::dequeue_peering_evt(OSDShard*, PG*, std::shared_ptr<PGPeeringEvent>, ThreadPool::TPHandle&)+0x2a0) [0x556ef499dd10]",
        "(ceph::osd::scheduler::PGPeeringItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x52) [0x556ef4bf31c2]",
        "(OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0x8bc) [0x556ef49b092c]",
        "(ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x23a) [0x556ef4f4109a]",
        "/usr/bin/ceph-osd(+0xc21654) [0x556ef4f41654]",
        "/lib64/libc.so.6(+0x8b569) [0x7f9808751569]",
        "/lib64/libc.so.6(+0x110760) [0x7f98087d6760]"
    ],
    "ceph_version": "20.2.1-405.5.hotfix.denaliTF.el9cp",
    "crash_id": "2026-10-30T01:15:26.467168Z_16d013c2-2223-4cf3-8a96-735e4f040d7b",
    "entity_name": "osd.4",
    "os_id": "rhel",
    "os_name": "Red Hat Enterprise Linux",
    "os_version": "9.8 (Plow)",
    "os_version_id": "9.8",
    "process_name": "ceph-osd",
    "stack_sig": "8b8f5abefc9d347d77c5cbde3c76e1c856d3d8e710ccc2d419c40fe87f650d8d",
    "timestamp": "2026-10-30T01:15:26.467168Z",
    "utsname_hostname": "ceph36",
    "utsname_machine": "x86_64",
    "utsname_release": "5.14.0-687.51.1.el9_8.x86_64",
    "utsname_sysname": "Linux",
    "utsname_version": "#1 SMP PREEMPT_DYNAMIC Tue Sep 22 15:05:00 EDT 2026"
}
</code></pre>

Actual Results:
Primary OSD aborts in PeeringState::Crashed with "we got a bad state machine event".

Expected Results:
RequestScrub,SetForceRecovery,SetForceBackfill (and similar mgr PG commands) received while PeeringState is in Reset should be ignored or deferred, not transition into Crashed / abort the OSD.

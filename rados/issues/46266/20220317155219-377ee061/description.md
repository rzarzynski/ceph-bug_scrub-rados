Hi. I was creating a new pool and one of my monitors crashed.
<pre><code class="text">
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]: /build/ceph-14.2.9/src/common/fork_function.h: In function 'int fork_function(int, std::ostream&, std::function<signed char()>)' thread 7fb044366700 time 2020-06-30 01
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]: /build/ceph-14.2.9/src/common/fork_function.h: 34: FAILED ceph_assert((*__errno_location ()) == 4)
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  ceph version 14.2.9 (581f22da52345dba46ee232b73b990f06029a2a0) nautilus (stable)
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x152) [0x7fb052913e22]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  2: (ceph::__ceph_assertf_fail(char const*, char const*, int, char const*, char const*, ...)+0) [0x7fb052913ffd]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  3: (CrushTester::test_with_fork(int)+0x81d) [0x7fb052e8e3dd]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  4: (OSDMonitor::prepare_new_pool(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >&, int, std::__cxx11::basic_string<char, std::char_tra
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  5: (OSDMonitor::prepare_command_impl(boost::intrusive_ptr<MonOpRequest>, std::map<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, boo
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  6: (OSDMonitor::prepare_command(boost::intrusive_ptr<MonOpRequest>)+0x122) [0x55c389edccb2]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  7: (OSDMonitor::prepare_update(boost::intrusive_ptr<MonOpRequest>)+0x193) [0x55c389ee0fc3]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  8: (PaxosService::dispatch(boost::intrusive_ptr<MonOpRequest>)+0x9be) [0x55c389e63d3e]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  9: (PaxosService::C_RetryMessage::_finish(int)+0x64) [0x55c389dd79c4]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  10: (C_MonOp::finish(int)+0x45) [0x55c389d7d0d5]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  11: (Context::complete(int)+0x9) [0x55c389d7a449]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  12: (void finish_contexts<std::__cxx11::list<Context*, std::allocator<Context*> > >(CephContext*, std::__cxx11::list<Context*, std::allocator<Context*> >&, int)+0xa8)
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  13: (Paxos::finish_round()+0x9b) [0x55c389e5b38b]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  14: (Paxos::handle_last(boost::intrusive_ptr<MonOpRequest>)+0xbff) [0x55c389e5c56f]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  15: (Paxos::dispatch(boost::intrusive_ptr<MonOpRequest>)+0x24b) [0x55c389e5cffb]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  16: (Monitor::dispatch_op(boost::intrusive_ptr<MonOpRequest>)+0x15c5) [0x55c389d743c5]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  17: (Monitor::_ms_dispatch(Message*)+0x4ca) [0x55c389d74a0a]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  18: (Monitor::ms_dispatch(Message*)+0x26) [0x55c389da4bd6]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  19: (Dispatcher::ms_dispatch2(boost::intrusive_ptr<Message> const&)+0x26) [0x55c389da0bb6]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  20: (DispatchQueue::entry()+0x1219) [0x7fb052b3e539]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  21: (DispatchQueue::DispatchThread::entry()+0xd) [0x7fb052bee93d]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  22: (()+0x76db) [0x7fb05178b6db]
Jun 30 01:10:29 afra-mon2 ceph-mon[231520]:  23: (clone()+0x3f) [0x7fb05097188f]
</code></pre>

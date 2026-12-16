<pre>
*** Caught signal (Segmentation fault) **
 in thread 7f47b1bbc640 thread_name:ms_dispatch
 ceph version 17.0.0-2075-g6808731ab32 (6808731ab324581eb3beaf3e5666b95a9645a10c) quincy (dev)
 1: /home/ideepika/ceph-base/ceph/build/bin/ceph-osd(+0x327ea16) [0x56315b338a16]
 2: /lib64/libpthread.so.0(+0x141e0) [0x7f47c45ba1e0]
 3: (boost::asio::executor::destroy()+0x1f) [0x56315b74167b]
 4: (boost::asio::executor::~executor()+0x18) [0x56315b741658]
 5: (boost::asio::detail::io_object_executor<boost::asio::executor>::~io_object_executor()+0x18) [0x56315b74aa62]
 6: (boost::asio::detail::io_object_impl<boost::asio::detail::deadline_timer_service<boost::asio::detail::chrono_time_traits<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock> > >, boost::asio::executor>::~io_object_impl()+0x36) [0x56315b74aa9c]
 7: (boost::asio::basic_waitable_timer<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock>, boost::asio::executor>::~basic_waitable_timer()+0x18) [0x56315b74aa46]
 8: (std::_Optional_payload_base<boost::asio::basic_waitable_timer<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock>, boost::asio::executor> >::_M_destroy()+0x20) [0x56315b748734]
 9: (std::_Optional_payload_base<boost::asio::basic_waitable_timer<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock>, boost::asio::executor> >::_M_reset()+0x24) [0x56315b745f1c]
 10: (std::_Optional_payload<boost::asio::basic_waitable_timer<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock>, boost::asio::executor>, false, false, false>::~_Optional_payload()+0x18) [0x56315b7439d6]
 11: (std::_Optional_base<boost::asio::basic_waitable_timer<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock>, boost::asio::executor>, false, false>::~_Optional_base()+0x18) [0x56315b742c70]
 12: (std::optional<boost::asio::basic_waitable_timer<std::chrono::_V2::steady_clock, boost::asio::wait_traits<std::chrono::_V2::steady_clock>, boost::asio::executor> >::~optional()+0x18) [0x56315b742c8c]
 13: (MonClient::MonCommand::~MonCommand()+0x1e) [0x56315b74333a]
 14: (MonClient::_finish_command(MonClient::MonCommand*, boost::system::error_code, std::basic_string_view<char, std::char_traits<char> >, ceph::buffer::v15_2_0::list&&)+0x2c9) [0x56315b737c1f]
 15: (MonClient::handle_mon_command_ack(MMonCommandAck*)+0x5cb) [0x56315b736d37]
 16: (MonClient::ms_dispatch(Message*)+0x5ba) [0x56315b72c088]
 17: (Dispatcher::ms_dispatch2(boost::intrusive_ptr<Message> const&)+0x5c) [0x56315a90b252]
 18: (Messenger::ms_deliver_dispatch(boost::intrusive_ptr<Message> const&)+0xe9) [0x56315b9877e5]
 19: (DispatchQueue::entry()+0x626) [0x56315b9865c6]
 20: (DispatchQueue::DispatchThread::entry()+0x1c) [0x56315b67f1b6]
 21: (Thread::entry_wrapper()+0x83) [0x56315b3c15d7]
 22: (Thread::_entry_func(void*)+0x18) [0x56315b3c154a]
 23: /lib64/libpthread.so.0(+0x93f9) [0x7f47c45af3f9]
 24: clone()
</pre>

tried ninja build on master and caught this segfault on fedora 33
commit on: 9e2ce9de3bf8a3dfbbd380f70ba7a253d260751c

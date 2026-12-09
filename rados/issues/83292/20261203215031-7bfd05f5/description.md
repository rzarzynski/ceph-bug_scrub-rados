valgrind error: InvalidWrite
Objecter::handle_osd_op_reply(boost::intrusive_ptr<MOSDOpReply const>)
Objecter::ms_fast_dispatch2(boost::intrusive_ptr<Message> const&)
DispatchQueue::fast_dispatch(boost::intrusive_ptr<Message> const&)

Sample valgrind log: https://qa-proxy.ceph.com/teuthology/anuchaithra-2026-11-13_11:50:11-rgw-wip-anrao1-testing-2026-11-13-0816-main-distro-default-trial/760483/remote/trial056/log/valgrind/

Sample teuthology log: https://qa-proxy.ceph.com/teuthology/anuchaithra-2026-11-13_11:50:11-rgw-wip-anrao1-testing-2026-11-13-0816-main-distro-default-trial/760483/teuthology.log

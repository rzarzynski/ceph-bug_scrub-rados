Test "rados/verify/{centos_latest ceph clusters/{fixed-2 openstack} d-thrash/default/{default thrashosds-health} mon_election/connectivity msgr-failures/few msgr/async-v2only objectstore/bluestore-low-osd-mem-target rados tasks/rados_api_tests validater/valgrind}"

http://pulpito.front.sepia.ceph.com/yuriw-2021-12-17_19:17:02-rados-wip-yuri3-testing-2021-12-17-0825-distro-default-smithi/6569207/

Caused:
Assertion `HAVE_FEATURE(features, SERVER_OCTOPUS)' failed.

2021-12-18T00:08:44.222 INFO:tasks.ceph.osd.5.smithi151.stderr:ceph-osd: /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-9707-ga73102d4/rpm/el8/BUILD/ceph-17.0.0-9707-ga73102d4/src/messages/MOSDRepOp.h:127: virtual void MOSDRepOp::encode_payload(uint64_t): Assertion `HAVE_FEATURE(features, SERVER_OCTOPUS)' failed.
2021-12-18T00:08:44.253 INFO:tasks.ceph.osd.3.smithi120.stderr:2021-12-18T00:08:44.137+0000 ea6a700 -1 received  signal: Hangup from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --soname-synonyms=somalloc=*tcmalloc* --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --xml=yes --xml-file=/var/log/ceph/valgrind/osd.3.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 3  (PID: 35068) UID: 0
2021-12-18T00:08:44.282 INFO:tasks.ceph.osd.2.smithi120.stderr:2021-12-18T00:08:44.136+0000 ee6a700 -1 received  signal: Hangup from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --soname-synonyms=somalloc=*tcmalloc* --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --xml=yes --xml-file=/var/log/ceph/valgrind/osd.2.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 2  (PID: 35067) UID: 0
2021-12-18T00:08:44.284 INFO:tasks.ceph.osd.5.smithi151.stderr:*** Caught signal (Aborted) **
2021-12-18T00:08:44.284 INFO:tasks.ceph.osd.5.smithi151.stderr: in thread 2de5d700 thread_name:tp_osd_tp
2021-12-18T00:08:44.418 INFO:tasks.ceph.osd.5.smithi151.stderr: ceph version 17.0.0-9707-ga73102d4 (a73102d4a8bb9378f707185ba2d1a9e105c3b138) quincy (dev)
2021-12-18T00:08:44.418 INFO:tasks.ceph.osd.5.smithi151.stderr: 1: /lib64/libpthread.so.0(+0x12b20) [0x6825b20]
2021-12-18T00:08:44.419 INFO:tasks.ceph.osd.5.smithi151.stderr: 2: gsignal()
2021-12-18T00:08:44.419 INFO:tasks.ceph.osd.5.smithi151.stderr: 3: abort()
2021-12-18T00:08:44.419 INFO:tasks.ceph.osd.5.smithi151.stderr: 4: /lib64/libc.so.6(+0x21c89) [0x7a52c89]
2021-12-18T00:08:44.419 INFO:tasks.ceph.osd.5.smithi151.stderr: 5: /lib64/libc.so.6(+0x2fa76) [0x7a60a76]
2021-12-18T00:08:44.420 INFO:tasks.ceph.osd.5.smithi151.stderr: 6: (MOSDRepOp::encode_payload(unsigned long)+0x2d0) [0xbb0960]
2021-12-18T00:08:44.420 INFO:tasks.ceph.osd.5.smithi151.stderr: 7: (Message::encode(unsigned long, int, bool)+0x2e) [0x101dade]
2021-12-18T00:08:44.420 INFO:tasks.ceph.osd.5.smithi151.stderr: 8: (ProtocolV2::prepare_send_message(unsigned long, Message*)+0x44) [0x12a3fb4]
2021-12-18T00:08:44.420 INFO:tasks.ceph.osd.5.smithi151.stderr: 9: (ProtocolV2::send_message(Message*)+0x3ae) [0x12a460e]
2021-12-18T00:08:44.421 INFO:tasks.ceph.osd.5.smithi151.stderr: 10: (AsyncConnection::send_message(Message*)+0x53e) [0x1280cbe]
2021-12-18T00:08:44.421 INFO:tasks.ceph.osd.5.smithi151.stderr: 11: (OSDService::send_message_osd_cluster(int, Message*, unsigned int)+0xf5) [0x7cf3c5]
2021-12-18T00:08:44.421 INFO:tasks.ceph.osd.5.smithi151.stderr: 12: (ReplicatedBackend::issue_op(hobject_t const&, eversion_t const&, unsigned long, osd_reqid_t, eversion_t, eversion_t, hobject_t, hobject_t, std::vector<pg_log_entry_t, std::allocator<pg_log_entry_t> > const&, std::optional<pg_hit_set_history_t>&, ReplicatedBackend::InProgressOp*, ceph::os::Transaction&)+0x557) [0xb99427]
2021-12-18T00:08:44.422 INFO:tasks.ceph.osd.5.smithi151.stderr: 13: (ReplicatedBackend::submit_transaction(hobject_t const&, object_stat_sum_t const&, eversion_t const&, std::unique_ptr<PGTransaction, std::default_delete<PGTransaction> >&&, eversion_t const&, eversion_t const&, std::vector<pg_log_entry_t, std::allocator<pg_log_entry_t> >&&, std::optional<pg_hit_set_history_t>&, Context*, unsigned long, osd_reqid_t, boost::intrusive_ptr<OpRequest>)+0xa94) [0xb9bc24]
2021-12-18T00:08:44.422 INFO:tasks.ceph.osd.5.smithi151.stderr: 14: (PrimaryLogPG::issue_repop(PrimaryLogPG::RepGather*, PrimaryLogPG::OpContext*)+0xc80) [0x8ed9a0]
2021-12-18T00:08:44.422 INFO:tasks.ceph.osd.5.smithi151.stderr: 15: (PrimaryLogPG::execute_ctx(PrimaryLogPG::OpContext*)+0x1097) [0x94ff97]
2021-12-18T00:08:44.422 INFO:tasks.ceph.osd.5.smithi151.stderr: 16: (PrimaryLogPG::do_op(boost::intrusive_ptr<OpRequest>&)+0x39be) [0x95455e]
2021-12-18T00:08:44.423 INFO:tasks.ceph.osd.5.smithi151.stderr: 17: (PrimaryLogPG::do_request(boost::intrusive_ptr<OpRequest>&, ThreadPool::TPHandle&)+0xe2e) [0x95b52e]
2021-12-18T00:08:44.423 INFO:tasks.ceph.osd.5.smithi151.stderr: 18: (OSD::dequeue_op(boost::intrusive_ptr<PG>, boost::intrusive_ptr<OpRequest>, ThreadPool::TPHandle&)+0x332) [0x7de142]
2021-12-18T00:08:44.423 INFO:tasks.ceph.osd.5.smithi151.stderr: 19: (ceph::osd::scheduler::PGOpItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x6f) [0xa9fb8f]
2021-12-18T00:08:44.423 INFO:tasks.ceph.osd.5.smithi151.stderr: 20: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xac8) [0x7fc088]
2021-12-18T00:08:44.423 INFO:tasks.ceph.osd.5.smithi151.stderr: 21: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x5c4) [0xeefeb4]
2021-12-18T00:08:44.424 INFO:tasks.ceph.osd.5.smithi151.stderr: 22: (ShardedThreadPool::WorkThreadSharded::entry()+0x14) [0xef1254]
2021-12-18T00:08:44.424 INFO:tasks.ceph.osd.5.smithi151.stderr: 23: /lib64/libpthread.so.0(+0x814a) [0x681b14a]
2021-12-18T00:08:44.424 INFO:tasks.ceph.osd.5.smithi151.stderr: 24: clone()

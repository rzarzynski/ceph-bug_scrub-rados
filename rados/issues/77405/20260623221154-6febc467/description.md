This is being reported for an old version but I've tried tracing any kind of changes in the code related to LOST_REVERT and throughout mark_all_unfound_lost(), recovery_primary(),  get_object_context(), create_object_context() I cannot find anything that
has been changed recently that indicates that this bug is fixed.

The guess here is that the version in reverting_to is causing the assert so either something is messing up the log entry completely or the reverting_to being populated is wrong

766644) [162,241,317] r=0 lpr=7766644 pi=[6671589,7766644)/3 crt=7766642'174472891 mlcod 0'0 active+recovery_wait+degraded m=1 u=1 mbc={} trimq=1499] enter Started/Primary/Active/Recovering
    -1> 2026-06-15T12:13:22.647+0200 7fe5d2fc0640 -1 /builddir/build/BUILD/ceph-16.2.12/src/osd/PrimaryLogPG.cc: In function 'void PrimaryLogPG::populate_obc_watchers(ObjectContextRef)' thread 7fe5d2fc0640 time 2026-06-15T12:13:22.645652+0200
/builddir/build/BUILD/ceph-16.2.12/src/osd/PrimaryLogPG.cc: 11377: FAILED ceph_assert((recovering.count(obc->obs.oi.soid) || !is_missing_object(obc->obs.oi.soid)) || (it_objects != recovery_state.get_pg_log().get_log().objects.end() && it_objects->second->op == pg_log_entry_t::LOST_REVERT && it_objects->second->reverting_to == obc->obs.oi.version))

 ceph version 16.2.12 (e37f34a69800de20630e6ec783964c27cb3ea547) pacific (stable)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x126) [0x559599b385ec]
 2: /usr/bin/ceph-osd(+0x38979a) [0x559599b3879a]
 3: /usr/bin/ceph-osd(+0x330b8a) [0x559599adfb8a]
 4: (PrimaryLogPG::create_object_context(object_info_t const&, SnapSetContext*)+0x126) [0x559599d94366]
 5: (PrimaryLogPG::get_object_context(hobject_t const&, bool, std::map<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, ceph::buffer::v15_2_0::list, std::less<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, ceph::buffer::v15_2_0::list> > > const*)+0x74b) [0x559599d94bfb]
 6: (PrimaryLogPG::recover_primary(unsigned long, ThreadPool::TPHandle&)+0xaff) [0x559599da038f]
 7: (PrimaryLogPG::start_recovery_ops(unsigned long, ThreadPool::TPHandle&, unsigned long*)+0x271) [0x559599da8c91]
 8: (OSD::do_recovery(PG*, unsigned int, unsigned long, ThreadPool::TPHandle&)+0x245) [0x559599c9b3c5]
 9: (ceph::osd::scheduler::PGRecovery::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x1d) [0x559599e3d15d]
 10: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xbca) [0x559599cb042a]
 11: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x2a3) [0x55959a17ec13]
 12: /usr/bin/ceph-osd(+0x9d01b4) [0x55959a17f1b4]
 13: /lib64/libc.so.6(+0x9f802) [0x7fe5f289f802]
 14: /lib64/libc.so.6(+0x3f450) [0x7fe5f283f450]

     0> 2026-06-15T12:13:22.651+0200 7fe5d2fc0640 -1 *** Caught signal (Aborted) **
 in thread 7fe5d2fc0640 thread_name:tp_osd_tp

 ceph version 16.2.12 (e37f34a69800de20630e6ec783964c27cb3ea547) pacific (stable)
 1: /usr/bin/ceph-osd(+0x99fdeb) [0x55959a14edeb]
 2: /lib64/libc.so.6(+0x54db0) [0x7fe5f2854db0]
 3: /lib64/libc.so.6(+0xa154c) [0x7fe5f28a154c]
 4: raise()
 5: abort()
 6: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x172) [0x559599b38638]
 7: /usr/bin/ceph-osd(+0x38979a) [0x559599b3879a]
 8: /usr/bin/ceph-osd(+0x330b8a) [0x559599adfb8a]
 9: (PrimaryLogPG::create_object_context(object_info_t const&, SnapSetContext*)+0x126) [0x559599d94366]
 10: (PrimaryLogPG::get_object_context(hobject_t const&, bool, std::map<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, ceph::buffer::v15_2_0::list, std::less<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, ceph::buffer::v15_2_0::list> > > const*)+0x74b) [0x559599d94bfb]
 11: (PrimaryLogPG::recover_primary(unsigned long, ThreadPool::TPHandle&)+0xaff) [0x559599da038f]
 12: (PrimaryLogPG::start_recovery_ops(unsigned long, ThreadPool::TPHandle&, unsigned long*)+0x271) [0x559599da8c91]
 13: (OSD::do_recovery(PG*, unsigned int, unsigned long, ThreadPool::TPHandle&)+0x245) [0x559599c9b3c5]
 14: (ceph::osd::scheduler::PGRecovery::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x1d) [0x559599e3d15d]
 15: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xbca) [0x559599cb042a]
 16: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x2a3) [0x55959a17ec13]
 17: /usr/bin/ceph-osd(+0x9d01b4) [0x55959a17f1b4]
 18: /lib64/libc.so.6(+0x9f802) [0x7fe5f289f802]
 19: /lib64/libc.so.6(+0x3f450) [0x7fe5f283f450]
 NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.

--- logging levels ---
   0/ 5 none
   0/ 1 lockdep
   0/ 1 context
   1/ 1 crush
   1/ 5 mds
   1/ 5 mds_balancer
   1/ 5 mds_locker
   1/ 5 mds_log
   1/ 5 mds_log_expire
   1/ 5 mds_migrator
   0/ 1 buffer
   0/ 1 timer
   0/ 1 filer
   0/ 1 striper
   0/ 1 objecter
   0/ 5 rados
   0/ 5 rbd
   0/ 5 rbd_mirror
   0/ 5 rbd_replay
   0/ 5 rbd_pwl
   0/ 5 journaler
   0/ 5 objectcacher
   0/ 5 immutable_obj_cache
   0/ 5 client
   5/ 5 osd
   0/ 5 optracker
   0/ 5 objclass
   1/ 3 filestore
   1/ 3 journal
   0/ 0 ms
   1/ 5 mon
   0/10 monc
   1/ 5 paxos
   0/ 5 tp
   1/ 5 auth
   1/ 5 crypto
   1/ 1 finisher
   1/ 1 reserver
   1/ 5 heartbeatmap
   1/ 5 perfcounter
   1/ 5 rgw
   1/ 5 rgw_sync
   1/10 civetweb
   1/ 5 javaclient
   1/ 5 asok
   1/ 1 throttle
   0/ 0 refs
   1/ 5 compressor
   1/ 5 bluestore
   1/ 5 bluefs
   1/ 3 bdev
   1/ 5 kstore
   4/ 5 rocksdb
   4/ 5 leveldb
   4/ 5 memdb
   1/ 5 fuse
   2/ 5 mgr
   1/ 5 mgrc
   1/ 5 dpdk
   1/ 5 eventtrace
   1/ 5 prioritycache
   0/ 5 test
   0/ 5 cephfs_mirror
   0/ 5 cephsqlite
  -2/-2 (syslog threshold)
  -1/-1 (stderr threshold)
--- pthread ID / name mapping for recent threads ---
  140624996828736 / osd_srv_heartbt
  140625005221440 / tp_osd_tp
  140625013614144 / tp_osd_tp
  140625022006848 / tp_osd_tp
  140625030399552 / tp_osd_tp
  140625038792256 / tp_osd_tp
  140625047184960 / tp_osd_tp
  140625055577664 / tp_osd_tp
  140625063970368 / tp_osd_tp
  140625072363072 / tp_osd_tp
  140625080755776 / tp_osd_tp
  140625089148480 / tp_osd_tp
  140625097541184 / tp_osd_tp
  140625105933888 / tp_osd_tp
  140625114326592 / tp_osd_tp
  140625122719296 / tp_osd_tp
  140625131112000 / tp_osd_tp
  140625282180672 / ms_dispatch
  140625290573376 / rocksdb:dump_st
  140625307358784 / cfin
  140625315751488 / bstore_kv_sync
  140625337886272 / safe_timer
  140625354671680 / ms_dispatch
  140625366107712 / bstore_mempool
  140625399678528 / rocksdb:low1
  140625408071232 / rocksdb:low0
  140625466820160 / fn_anonymous
  140625491998272 / safe_timer
  140625500390976 / io_context_pool
  140625517176384 / safe_timer
  140625542354496 / io_context_pool
  140625550747200 / admin_socket
  140625559139904 / msgr-worker-2
  140625567532608 / msgr-worker-1
  140625575925312 / msgr-worker-0
  140625609564096 / ceph-osd
  max_recent     10000
  max_new        10000
  log_file /var/log/ceph/ceph-osd.162.log
--- end dump of recent events ---

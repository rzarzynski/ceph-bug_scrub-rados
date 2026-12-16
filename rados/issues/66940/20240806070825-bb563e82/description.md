/a/yuriw-2024-06-20_13:40:24-rados-wip-yuri10-testing-2024-06-19-1225-distro-default-smithi/7765377

please check osd.7:
<pre>
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs _flush_data h 0x563cf3fc9200 pos now 0x6030f0
2024-06-21T04:59:07.163+0000 7f85b840e640 10 bluefs _claim_completed_aios got 0 aios
2024-06-21T04:59:07.163+0000 7f85b840e640 10 _wait_for_aio 0x563cf3fc9200
2024-06-21T04:59:07.163+0000 7f85b840e640 10 bluefs _wait_for_aio 0x563cf3fc9200 done in 0.000000
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs _flush_bdev
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs _signal_dirty_to_log_D dirty_seq = 7410 (was clean)
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs fsync file metadata was dirty (7410) on file(ino 35 size 0x6030f0 mtime 2024-06-21T04:59:07.164836+0000 allocated 11a0000 alloc_commit 11a0000 extents [1:0x4cb2000~11a0000]), flushing log
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs _consume_dirty 1 dirty.files
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs _consume_dirty   op_file_update_inc file(ino 35 size 0x6030f0 mtime 2024-06-21T04:59:07.164836+0000 allocated 11a0000 alloc_commit 11a0000 extents [1:0x4cb2000~11a0000])
2024-06-21T04:59:07.163+0000 7f85b840e640 10 bluefs _flush_and_sync_log_core txn(seq 7410 len 0x20 crc 0xbca47efd)
2024-06-21T04:59:07.163+0000 7f85b840e640 20 bluefs _flush_data in 1:0x5e52000~820000 x_off 0x4ba000
2024-06-21T04:59:07.164+0000 7f85b840e640 20 bluefs _flush_data h 0x563cf1c8dc80 pos now 0xceb000
2024-06-21T04:59:07.164+0000 7f85b840e640 10 bluefs _claim_completed_aios got 1 aios
2024-06-21T04:59:07.164+0000 7f85b840e640 10 _wait_for_aio 0x563cf1c8dc80
2024-06-21T04:59:07.164+0000 7f85b840e640 10 bluefs _wait_for_aio 0x563cf1c8dc80 done in 0.000006
2024-06-21T04:59:07.164+0000 7f85b840e640 20 bluefs _flush_bdev
2024-06-21T04:59:07.164+0000 7f85a83ee640 -1 /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/19.0.0-3223-g961a5ccb/rpm/el9/BUILD/ceph-19.0.0-3223-g961a5ccb/src/os/bluestore/BlueStore.cc: In function 'void BlueStore::_txc_add_transaction(BlueStore::TransContext*, ObjectStore::Transaction*)' thread 7f85a83ee640 time 2024-06-21T04:59:07.163701+0000
/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/19.0.0-3223-g961a5ccb/rpm/el9/BUILD/ceph-19.0.0-3223-g961a5ccb/src/os/bluestore/BlueStore.cc: 15128: ceph_abort_msg("unexpected error")

 ceph version 19.0.0-3223-g961a5ccb (961a5ccb260829af2bdb3e96f377ce07199bcdae) squid (rc)
 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xc6) [0x563cef14111c]
 2: ceph-osd(+0x3ddea7) [0x563cef12eea7]
 3: (BlueStore::queue_transactions(boost::intrusive_ptr<ObjectStore::CollectionImpl>&, std::vector<ceph::os::Transaction, std::allocator<ceph::os::Transaction> >&, boost::intrusive_ptr<TrackedOp>, ThreadPool::TPHandle*)+0x2e3) [0x563cef71fbd3]
 4: (ReplicatedBackend::do_repop(boost::intrusive_ptr<OpRequest>)+0xd9f) [0x563cef60e03f]
 5: (ReplicatedBackend::_handle_message(boost::intrusive_ptr<OpRequest>)+0x1e7) [0x563cef60f4f7]
 6: (PGBackend::handle_message(boost::intrusive_ptr<OpRequest>)+0x56) [0x563cef44bea6]
 7: (PrimaryLogPG::do_request(boost::intrusive_ptr<OpRequest>&, ThreadPool::TPHandle&)+0x80d) [0x563cef395ccd]
 8: (OSD::dequeue_op(boost::intrusive_ptr<PG>, boost::intrusive_ptr<OpRequest>, ThreadPool::TPHandle&)+0x197) [0x563cef2cf9c7]
 9: (ceph::osd::scheduler::PGOpItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x69) [0x563cef508749]
 10: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xd07) [0x563cef2e85c7]
 11: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x2aa) [0x563cef7e328a]
 12: ceph-osd(+0xa92834) [0x563cef7e3834]
 13: /lib64/libc.so.6(+0x89c02) [0x7f85c8489c02]
 14: /lib64/libc.so.6(+0x10ec40) [0x7f85c850ec40]

2024-06-21T04:59:07.166+0000 7f85b840e640 20 bluefs _clear_dirty_set_stable_D seq_stable 7410
2024-06-21T04:59:07.166+0000 7f85b840e640 20 bluefs _clear_dirty_set_stable_D cleaned file 35
</pre>

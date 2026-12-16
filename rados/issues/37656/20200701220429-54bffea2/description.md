<pre>
2018-12-13T16:44:55.693 INFO:teuthology.orchestra.run.smithi091:Running:
2018-12-13T16:44:55.693 INFO:teuthology.orchestra.run.smithi091:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.6.asok dump_historic_ops
2018-12-13T16:44:55.698 INFO:tasks.ceph.osd.6.smithi091.stderr:2018-12-13 16:44:55.693 7f62e5052700 -1 filestore(/var/lib/ceph/osd/ceph-6)  error (17) File exists not handled on operation 0xec8e000 (8205.0.0, or op 0, counting from 0)
2018-12-13T16:44:55.702 INFO:tasks.ceph.osd.6.smithi091.stderr:/build/ceph-14.0.1-1674-g822b02c/src/os/filestore/FileStore.cc: In function 'void FileStore::_do_transaction(ObjectStore::Transaction&, uint64_t, int, ThreadPool::TPHandle*, const char*)' thread 7f62e5052700 time 2018-12-13 16:44:55.697661
2018-12-13T16:44:55.702 INFO:tasks.ceph.osd.6.smithi091.stderr:/build/ceph-14.0.1-1674-g822b02c/src/os/filestore/FileStore.cc: 3293: abort()
2018-12-13T16:44:55.702 INFO:tasks.ceph.osd.6.smithi091.stderr: ceph version 14.0.1-1674-g822b02c (822b02ce1b5d8d2126974c0b6aec117223b299b2) nautilus (dev)
2018-12-13T16:44:55.702 INFO:tasks.ceph.osd.6.smithi091.stderr: 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xda) [0x82cd64]
2018-12-13T16:44:55.702 INFO:tasks.ceph.osd.6.smithi091.stderr: 2: (FileStore::_do_transaction(ObjectStore::Transaction&, unsigned long, int, ThreadPool::TPHandle*, char const*)+0xa58) [0xd01e18]
2018-12-13T16:44:55.703 INFO:tasks.ceph.osd.6.smithi091.stderr: 3: (FileStore::_do_transactions(std::vector<ObjectStore::Transaction, std::allocator<ObjectStore::Transaction> >&, unsigned long, ThreadPool::TPHandle*, char const*)+0x48) [0xd08d08]
2018-12-13T16:44:55.703 INFO:tasks.ceph.osd.6.smithi091.stderr: 4: (FileStore::_do_op(FileStore::OpSequencer*, ThreadPool::TPHandle&)+0x1a4) [0xd08ee4]
2018-12-13T16:44:55.703 INFO:tasks.ceph.osd.6.smithi091.stderr: 5: (ThreadPool::worker(ThreadPool::WorkThread*)+0xbee) [0xfc12de]
2018-12-13T16:44:55.703 INFO:tasks.ceph.osd.6.smithi091.stderr: 6: (ThreadPool::WorkThread::entry()+0x10) [0xfca540]
2018-12-13T16:44:55.703 INFO:tasks.ceph.osd.6.smithi091.stderr: 7: (()+0x76ba) [0x7f62f6ebd6ba]
2018-12-13T16:44:55.703 INFO:tasks.ceph.osd.6.smithi091.stderr: 8: (clone()+0x6d) [0x7f62f64c441d]
</pre>

/a/nojha-2018-12-13_15:13:17-rados-master-distro-basic-smithi/3358402/

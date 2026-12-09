<pre>
2017-07-15T02:55:10.614 INFO:teuthology.orchestra.run.smithi056.stderr:*** Caught signal (Aborted) **
2017-07-15T02:55:10.619 INFO:teuthology.orchestra.run.smithi056.stderr: in thread 7f1f8ac38700 thread_name:tp_fstore_op
2017-07-15T02:55:10.624 INFO:teuthology.orchestra.run.smithi056.stderr:2017-07-15 02:45:57.382548 7f1f8ac38700  1 heartbeat_map reset_timeout 'tp_fstore_op thread tp_fstore_op' had timed out after 60
2017-07-15T02:55:10.635 INFO:teuthology.orchestra.run.smithi056.stderr:2017-07-15 02:45:57.382553 7f1f8ac38700  1 heartbeat_map reset_timeout 'tp_fstore_op thread tp_fstore_op' had suicide timed out after 180
2017-07-15T02:55:10.705 INFO:teuthology.orchestra.run.smithi056.stderr: ceph version 12.1.0-1031-gdd18742 (dd18742dccce8eca3739739fcc22f4ee0605f186) luminous (rc)
2017-07-15T02:55:10.709 INFO:teuthology.orchestra.run.smithi056.stderr: 1: (()+0x3c06d9) [0x7f1f990e76d9]
2017-07-15T02:55:10.713 INFO:teuthology.orchestra.run.smithi056.stderr: 2: (()+0x10330) [0x7f1f986f0330]
2017-07-15T02:55:10.716 INFO:teuthology.orchestra.run.smithi056.stderr: 3: (pthread_kill()+0x31) [0x7f1f986ed611]
2017-07-15T02:55:10.719 INFO:teuthology.orchestra.run.smithi056.stderr: 4: (ceph::HeartbeatMap::_check(ceph::heartbeat_handle_d const*, char const*, long)+0xf0) [0x7f1f8f909470]
2017-07-15T02:55:10.722 INFO:teuthology.orchestra.run.smithi056.stderr: 5: (ceph::HeartbeatMap::reset_timeout(ceph::heartbeat_handle_d*, long, long)+0x72) [0x7f1f8f9098b2]
2017-07-15T02:55:10.724 INFO:teuthology.orchestra.run.smithi056.stderr: 6: (FileStore::_do_transaction(ObjectStore::Transaction&, unsigned long, int, ThreadPool::TPHandle*)+0x30a) [0x7f1f98f185ba]
2017-07-15T02:55:10.726 INFO:teuthology.orchestra.run.smithi056.stderr: 7: (FileStore::_do_transactions(std::vector<ObjectStore::Transaction, std::allocator<ObjectStore::Transaction> >&, unsigned long, ThreadPool::TPHandle*)+0x3b) [0x7f1f98f1df5b]
2017-07-15T02:55:10.728 INFO:teuthology.orchestra.run.smithi056.stderr: 8: (FileStore::_do_op(FileStore::OpSequencer*, ThreadPool::TPHandle&)+0x3bc) [0x7f1f98f1e34c]
2017-07-15T02:55:10.731 INFO:teuthology.orchestra.run.smithi056.stderr: 9: (ThreadPool::worker(ThreadPool::WorkThread*)+0xb65) [0x7f1f8f6def75]
2017-07-15T02:55:10.733 INFO:teuthology.orchestra.run.smithi056.stderr: 10: (ThreadPool::WorkThread::entry()+0x10) [0x7f1f8f6dff80]
2017-07-15T02:55:10.736 INFO:teuthology.orchestra.run.smithi056.stderr: 11: (()+0x8184) [0x7f1f986e8184]
2017-07-15T02:55:10.744 INFO:teuthology.orchestra.run.smithi056.stderr: 12: (clone()+0x6d) [0x7f1f8e42237d]
2017-07-15T02:55:10.746 INFO:teuthology.orchestra.run.smithi056.stderr:2017-07-15 02:45:57.385095 7f1f8ac38700 -1 *** Caught signal (Aborted) **
2017-07-15T02:55:10.752 INFO:teuthology.orchestra.run.smithi056.stderr: in thread 7f1f8ac38700 thread_name:tp_fstore_op
</pre>
/a/sage-2017-07-15_01:35:06-rados-wip-sage-testing-distro-basic-smithi/1400189
/a/sage-2017-07-15_01:35:06-rados-wip-sage-testing-distro-basic-smithi/1400162
/a/sage-2017-07-16_18:55:07-rados-master-distro-basic-smithi/1406170

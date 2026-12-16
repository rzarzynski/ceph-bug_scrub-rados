<pre>
2018-10-03T10:16:57.845 INFO:tasks.ceph.osd.7.smithi149.stderr:/build/ceph-14.0.0-3811-gb36adc9/src/osd/OSD.cc: In function 'void OSDShard::register_and_wake_split_child(PG*)' thread 7f9e1e06e700 time 2018-10-03 10:16:57.843713
2018-10-03T10:16:57.845 INFO:tasks.ceph.osd.7.smithi149.stderr:/build/ceph-14.0.0-3811-gb36adc9/src/osd/OSD.cc: 10109: FAILED ceph_assert(p != pg_slots.end())
2018-10-03T10:16:57.903 INFO:teuthology.orchestra.run.smithi149:Running: 'sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.6.asok dump_blocked_ops'
2018-10-03T10:16:57.936 INFO:tasks.ceph.osd.3.smithi060.stderr:2018-10-03 10:16:57.931 7f4d82e81700 -1 received  signal: Hangup from /usr/bin/python /usr/bin/daemon-helper kill ceph-osd -f --cluster ceph -i 3  (PID: 11231) UID: 0
2018-10-03T10:16:58.036 INFO:tasks.ceph.osd.6.smithi149.stderr:2018-10-03 10:16:58.032 7f186a51a700 -1 received  signal: Hangup from /usr/bin/python /usr/bin/daemon-helper kill ceph-osd -f --cluster ceph -i 6  (PID: 11089) UID: 0
2018-10-03T10:16:58.044 INFO:tasks.ceph.osd.7.smithi149.stderr: ceph version 14.0.0-3811-gb36adc9 (b36adc93ab29e9108ef784e767962f948a1e1b9d) nautilus (dev)
2018-10-03T10:16:58.044 INFO:tasks.ceph.osd.7.smithi149.stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x158) [0x561c0314b875]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 2: (ceph::__ceph_assertf_fail(char const*, char const*, int, char const*, char const*, ...)+0) [0x561c0314ba52]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 3: (OSDShard::register_and_wake_split_child(PG*)+0x805) [0x561c03297605]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 4: (OSD::_finish_splits(std::set<boost::intrusive_ptr<PG>, std::less<boost::intrusive_ptr<PG> >, std::allocator<boost::intrusive_ptr<PG> > >&)+0x13a) [0x561c0329779a]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 5: (Context::complete(int)+0x9) [0x561c0329fcb9]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 6: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0x76c) [0x561c03283a1c]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 7: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x496) [0x561c038c6f66]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 8: (ShardedThreadPool::WorkThreadSharded::entry()+0x10) [0x561c038ce720]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 9: (()+0x76db) [0x7f9e461b96db]
2018-10-03T10:16:58.045 INFO:tasks.ceph.osd.7.smithi149.stderr: 10: (clone()+0x3f) [0x7f9e44f5488f]
</pre>

/a/nojha-2018-10-02_20:12:26-rados-master-distro-basic-smithi/3094858/

After increasing a pool pg_num from 256 to 512, all osds are down.

On startup, they take all of the memory. After stopping the oom-killer and increasing the swap memory, the OSD eventually dies with this stacktrace.

 ceph version 15.2.14 (cd3bb7e87a2f62c1b862ff3fd8b1eec13391a5be) octopus (stable)
 1: (()+0x12b20) [0x7f258613db20]
 2: (pthread_kill()+0x35) [0x7f258613a8d5]
 3: (ceph::HeartbeatMap::_check(ceph::heartbeat_handle_d const*, char const*, unsigned long)+0x258) [0x55f84c76e808]
 4: (ceph::HeartbeatMap::reset_timeout(ceph::heartbeat_handle_d*, unsigned long, unsigned long)+0x262) [0x55f84c76ee52]
 5: (OSD::advance_pg(unsigned int, PG*, ThreadPool::TPHandle&, PeeringCtx&)+0x7a3) [0x55f84c15d613]
 6: (OSD::dequeue_peering_evt(OSDShard*, PG*, std::shared_ptr<PGPeeringEvent>, ThreadPool::TPHandle&)+0xa4) [0x55f84c15f2d4]
 7: (ceph::osd::scheduler::PGPeeringItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x56) [0x55f84c391396]
 8: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0x12ef) [0x55f84c15217f]
 9: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x5c4) [0x55f84c7906f4]
 10: (ShardedThreadPool::WorkThreadSharded::entry()+0x14) [0x55f84c793354]
 11: (()+0x814a) [0x7f258613314a]
 12: (clone()+0x43) [0x7f2584e63dc3]

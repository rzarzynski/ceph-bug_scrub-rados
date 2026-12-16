/a/yuriw-2025-07-01_21:01:48-rados-wip-yuri11-testing-2025-07-01-1146-tentacle-distro-default-smithi/8365385

Test Description:
rados/singleton/{all/mon-stretch-pool mon_election/connectivity msgr-failures/none msgr/async objectstore/{bluestore/{alloc$/{btree} base mem$/{normal-1} onode-segment$/{256K} write$/{v1/{compr$/{no$/{no}} v1}}}} rados supported-random-distro$/{ubuntu_latest}}

Multiple aborts are observed shortly after starting the cephfs_test_runner -> test_set_stretch_pool_no_active_pgs test

The first set of crashes on multiple OSDs was observed immediately after initiating IOs on newly created pool 'pool_stretch'
with replicated_rule_custom rule shown below:

<pre>

2025-07-02T00:07:26.752 INFO:tasks.cephfs_test_runner:Starting test: test_set_stretch_pool_no_active_pgs (tasks.stretch_cluster.TestStretchCluster)
Test setting a pool to stretch cluster and checks whether
2025-07-02T00:07:26.752 INFO:tasks.cephfs_test_runner:test_set_stretch_pool_no_active_pgs (tasks.stretch_cluster.TestStretchCluster)

...

2025-07-02T00:07:28.740 INFO:tasks.ceph.ceph_manager.ceph:creating pool_name pool_stretch
2025-07-02T00:07:28.740 DEBUG:teuthology.orchestra.run.smithi118:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool create pool_stretch 16
2025-07-02T00:07:29.773 INFO:teuthology.orchestra.run.smithi118.stderr:pool 'pool_stretch' created
2025-07-02T00:07:29.803 DEBUG:teuthology.orchestra.run.smithi118:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool set pool_stretch min_size 3
2025-07-02T00:07:30.804 INFO:teuthology.orchestra.run.smithi118.stderr:set pool 4 min_size to 3
2025-07-02T00:07:30.861 DEBUG:teuthology.orchestra.run.smithi118:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool application enable pool_stretch rados --yes-i-really-mean-it || true
2025-07-02T00:07:31.989 INFO:teuthology.orchestra.run.smithi118.stderr:enabled application 'rados' on pool 'pool_stretch'
2025-07-02T00:07:33.021 DEBUG:teuthology.orchestra.run.smithi118:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool set pool_stretch size 6
2025-07-02T00:07:34.038 INFO:teuthology.orchestra.run.smithi118.stderr:set pool 4 size to 6
2025-07-02T00:07:34.061 DEBUG:teuthology.orchestra.run.smithi118:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool set pool_stretch crush_rule replicated_rule_custom
2025-07-02T00:07:35.091 INFO:teuthology.orchestra.run.smithi118.stderr:set pool 4 crush_rule to replicated_rule_custom
2025-07-02T00:07:35.114 DEBUG:teuthology.orchestra.run.smithi118:> rados -p pool_stretch bench 10 write -t 16
2025-07-02T00:07:35.154 INFO:teuthology.orchestra.run.smithi118.stdout:hints = 1
2025-07-02T00:07:35.155 INFO:teuthology.orchestra.run.smithi118.stdout:Maintaining 16 concurrent writes of 4194304 bytes to objects of size 4194304 for up to 10 seconds or 0 objects
2025-07-02T00:07:35.155 INFO:teuthology.orchestra.run.smithi118.stdout:Object prefix: benchmark_data_smithi118_33570
2025-07-02T00:07:35.187 INFO:teuthology.orchestra.run.smithi118.stdout:  sec Cur ops   started  finished  avg MB/s  cur MB/s last lat(s)  avg lat(s)
2025-07-02T00:07:35.187 INFO:teuthology.orchestra.run.smithi118.stdout:    0       0         0         0         0         0           -           0
2025-07-02T00:07:36.187 INFO:teuthology.orchestra.run.smithi118.stdout:    1      16        16         0         0         0           -           0
2025-07-02T00:07:37.187 INFO:teuthology.orchestra.run.smithi118.stdout:    2      16        90        74   147.983       148    0.212716    0.405402
2025-07-02T00:07:38.187 INFO:teuthology.orchestra.run.smithi118.stdout:    3      16       151       135    179.98       244    0.424679     0.33427
2025-07-02T00:07:39.187 INFO:teuthology.orchestra.run.smithi118.stdout:    4      16       232       216   215.974       324    0.100007    0.287656
2025-07-02T00:07:40.187 INFO:teuthology.orchestra.run.smithi118.stdout:    5      16       314       298   238.372       328    0.239399    0.263996
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr:./src/blk/kernel/KernelDevice.cc: In function 'void KernelDevice::_aio_thread()' thread 7fcf6fcc0640 time 2025-07-02T00:07:40.220169+0000
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr:./src/blk/kernel/KernelDevice.cc: 708: ceph_abort_msg("Unexpected IO error. This may suggest a hardware issue. Please check your kernel log!")
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr: ceph version 20.0.0-2373-g3483b0a1 (3483b0a12e0dea581259872129d09c8dfdc0e7e6) tentacle (dev - None)
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr: 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xb7) [0x55d7375cabd9]
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr: 2: (KernelDevice::_aio_thread()+0xa22) [0x55d738031c72]
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr: 3: ceph-osd(+0xeac521) [0x55d738032521]
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr: 4: /lib/x86_64-linux-gnu/libc.so.6(+0x94ac3) [0x7fcf7db2cac3]
2025-07-02T00:07:40.223 INFO:tasks.ceph.osd.5.smithi118.stderr: 5: /lib/x86_64-linux-gnu/libc.so.6(+0x126850) [0x7fcf7dbbe850]
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr:2025-07-02T00:07:40.215+0000 7fcf6fcc0640 -1 bdev(0x55d7783adc00 /var/lib/ceph/osd/ceph-5/block) _aio_thread got r=-28 ((28) No space left on device)
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr:*** Caught signal (Aborted) **
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr: in thread 7fcf6fcc0640 thread_name:bstore_aio
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr: ceph version 20.0.0-2373-g3483b0a1 (3483b0a12e0dea581259872129d09c8dfdc0e7e6) tentacle (dev - None)
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr: 1: /lib/x86_64-linux-gnu/libc.so.6(+0x42520) [0x7fcf7dada520]
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr: 2: pthread_kill()
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr: 3: raise()
2025-07-02T00:07:40.224 INFO:tasks.ceph.osd.5.smithi118.stderr: 4: abort()
2025-07-02T00:07:40.225 INFO:tasks.ceph.osd.5.smithi118.stderr: 5: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0x16a) [0x55d7375cac8c]
2025-07-02T00:07:40.225 INFO:tasks.ceph.osd.5.smithi118.stderr: 6: (KernelDevice::_aio_thread()+0xa22) [0x55d738031c72]
2025-07-02T00:07:40.225 INFO:tasks.ceph.osd.5.smithi118.stderr: 7: ceph-osd(+0xeac521) [0x55d738032521]
2025-07-02T00:07:40.225 INFO:tasks.ceph.osd.5.smithi118.stderr: 8: /lib/x86_64-linux-gnu/libc.so.6(+0x94ac3) [0x7fcf7db2cac3]
2025-07-02T00:07:40.225 INFO:tasks.ceph.osd.5.smithi118.stderr: 9: /lib/x86_64-linux-gnu/libc.so.6(+0x126850) [0x7fcf7dbbe850]
2025-07-02T00:07:40.235 INFO:tasks.ceph.osd.5.smithi118.stderr:2025-07-02T00:07:40.219+0000 7fcf6fcc0640 -1 ./src/blk/kernel/KernelDevice.cc: In function 'void KernelDevice::_aio_thread()' thread 7fcf6fcc0640 time 2025-07-02T00:07:40.220169+0000
2025-07-02T00:07:40.235 INFO:tasks.ceph.osd.5.smithi118.stderr:./src/blk/kernel/KernelDevice.cc: 708: ceph_abort_msg("Unexpected IO error. This may suggest a hardware issue. Please check your kernel log!")
</pre>

A few minutes later, multiple mons experienced the same "no space" situation on the DB device and aborted:

<pre>
2025-07-02T00:12:19.502 INFO:tasks.ceph.mon.g.smithi118.stderr:2025-07-02T00:12:19.501+0000 7f741893d640 -1 rocksdb: submit_common error: IO error: No space left on device: While open a file for appending: /var/lib/ceph/mon/ceph-g/store.db/000018.log: No space left on device code = ^E Rocksdb transaction:
2025-07-02T00:12:19.503 INFO:tasks.ceph.mon.g.smithi118.stderr:PutCF( prefix = paxos key = '740' value size = 5306)
2025-07-02T00:12:19.503 INFO:tasks.ceph.mon.g.smithi118.stderr:PutCF( prefix = paxos key = 'pending_v' value size = 8)
2025-07-02T00:12:19.503 INFO:tasks.ceph.mon.g.smithi118.stderr:PutCF( prefix = paxos key = 'pending_pn' value size = 8)
2025-07-02T00:12:19.504 INFO:tasks.ceph.mon.g.smithi118.stderr:./src/mon/MonitorDBStore.h: In function 'int MonitorDBStore::apply_transaction(MonitorDBStore::TransactionRef)' thread 7f741893d640 time 2025-07-02T00:12:19.502700+0000
2025-07-02T00:12:19.504 INFO:tasks.ceph.mon.g.smithi118.stderr:./src/mon/MonitorDBStore.h: 356: ceph_abort_msg("failed to write to db")
2025-07-02T00:12:19.504 INFO:tasks.ceph.mon.g.smithi118.stderr: ceph version 20.0.0-2373-g3483b0a1 (3483b0a12e0dea581259872129d09c8dfdc0e7e6) tentacle (dev - None)
2025-07-02T00:12:19.504 INFO:tasks.ceph.mon.g.smithi118.stderr: 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xc4) [0x7f741ee5bc82]
2025-07-02T00:12:19.504 INFO:tasks.ceph.mon.g.smithi118.stderr: 2: ceph-mon(+0x26bbe0) [0x55703308fbe0]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 3: (Paxos::begin(ceph::buffer::v15_2_0::list&)+0x966) [0x5570331fdb96]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 4: (Paxos::propose_pending()+0x13f) [0x5570332049af]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 5: (Paxos::trigger_propose()+0x146) [0x557033205546]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 6: (PaxosService::propose_pending()+0x288) [0x557033205958]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 7: ceph-mon(+0x26beed) [0x55703308feed]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 8: (CommonSafeTimer<std::mutex>::timer_thread()+0x124) [0x7f741ef63514]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 9: /usr/lib/ceph/libceph-common.so.2(+0x292fa1) [0x7f741ef63fa1]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 10: /lib/x86_64-linux-gnu/libc.so.6(+0x94ac3) [0x7f741e554ac3]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr: 11: /lib/x86_64-linux-gnu/libc.so.6(+0x126850) [0x7f741e5e6850]
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr:2025-07-02T00:12:19.501+0000 7f741893d640 -1 ./src/mon/MonitorDBStore.h: In function 'int MonitorDBStore::apply_transaction(MonitorDBStore::TransactionRef)' thread 7f741893d640 time 2025-07-02T00:12:19.502700+0000
2025-07-02T00:12:19.505 INFO:tasks.ceph.mon.g.smithi118.stderr:./src/mon/MonitorDBStore.h: 356: ceph_abort_msg("failed to write to db")
</pre>

The test apparently hung thereafter (along with the rados bench process) and was ultimately timed
out after ~7.5 hrs:

<pre>
2025-07-02T07:52:40.365 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
2025-07-02T07:52:40.365 DEBUG:teuthology.task.console_log:Killing console logger for smithi118
2025-07-02T07:52:40.367 DEBUG:teuthology.exit:Finished running handlers
</pre>

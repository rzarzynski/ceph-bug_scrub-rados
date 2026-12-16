Seen in /a/jenkins-build-2026-12-03_06:05:23-rados-main-distro-default-trial/816469
Test description: 
<pre>
    description: rados/thrash-erasure-code/{ceph clusters/fixed-4 erasure-code/{ec_optimizations/off/{off
    profile/lrc-k=4-m=2-l=3} fast/normal} mon_election/classic msgr-failures/osd-dispatch-delay
    objectstore/{bluestore/{alloc$/{stupid} base mem$/{normal-1} onode-segment$/{512K-onoff}
    write$/{random/{compr$/{no$/{no}} random}}}} pool-migration$/{none-1} rados recovery-overrides/{more-partial-recovery}
    supported-random-distro/{ubuntu_26.04} thrashers/default thrashosds-health workloads/rados-pool-snaps-overwrites}
</pre>

<pre>
2026-12-03T07:04:45.312 INFO:teuthology.orchestra.run.trial031.stderr:2026-12-03T07:04:45.305+0000 77122ce71ec0 -1 rocksdb: reshard_cleanup Failed to drop column: L-0
2026-12-03T07:04:45.313 INFO:teuthology.orchestra.run.trial031.stderr:error resharding: (22) Invalid argument
2026-12-03T07:04:45.374 INFO:tasks.thrashosds.thrasher:running fsck to verify new sharding on osd.5
2026-12-03T07:04:45.375 DEBUG:teuthology.orchestra.run.trial031:> sudo ceph-bluestore-tool --err-to-stderr --no-mon-config '--log-file=/var/log/ceph/bluestore_tool.$pid.log' --log-level=10 --path /var/lib/ceph/osd/ceph-5 fsck
2026-12-03T07:04:45.392 INFO:tasks.ceph.osd.6.trial066.stderr:2026-12-03T07:04:45.385+0000 77740acfd6c0 -1 received  signal: Hangup from /usr/bin/python3 /usr/bin/daemon-helper kill ceph-osd -f --cluster ceph -i 6  (PID: 14874) UID: 0
2026-12-03T07:04:45.425 INFO:teuthology.orchestra.run.trial066.stdout:{
2026-12-03T07:04:45.425 INFO:teuthology.orchestra.run.trial066.stdout:    "ops": [],
2026-12-03T07:04:45.426 INFO:teuthology.orchestra.run.trial066.stdout:    "complaint_time": 30,
2026-12-03T07:04:45.426 INFO:teuthology.orchestra.run.trial066.stdout:    "num_blocked_ops": 0
2026-12-03T07:04:45.426 INFO:teuthology.orchestra.run.trial066.stdout:}
2026-12-03T07:04:45.435 DEBUG:teuthology.orchestra.run.trial066:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.6.asok dump_historic_ops
2026-12-03T07:04:45.448 INFO:teuthology.orchestra.run.trial031.stderr:ceph-bluestore-tool: ./src/rocksdb/db/db_impl/db_impl_readonly.cc:144: virtual rocksdb::Iterator* rocksdb::DBImplReadOnly::NewIterator(const rocksdb::ReadOptions&, rocksdb::ColumnFamilyHandle*): Assertion `column_family' failed.
2026-12-03T07:04:45.448 INFO:teuthology.orchestra.run.trial031.stderr:*** Caught signal (Aborted) **
2026-12-03T07:04:45.448 INFO:teuthology.orchestra.run.trial031.stderr: in thread 79d70d0b0ec0 thread_name:ceph-bluestore-
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: ceph version 22.0.0-1988-g989bf485 (989bf4855e437d234d587122ec9d1490b7493d78) vampire (dev - None)
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 1: /usr/lib/x86_64-linux-gnu/libc.so.6(+0x45cb0) [0x79d70e445cb0]
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 2: pthread_kill()
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 3: gsignal()
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 4: abort()
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 5: /usr/lib/x86_64-linux-gnu/libc.so.6(+0x29979) [0x79d70e429979]
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 6: __assert_fail()
2026-12-03T07:04:45.449 INFO:teuthology.orchestra.run.trial031.stderr: 7: ceph-bluestore-tool(+0x2fd392) [0x5936e50cb392]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 8: (ShardMergeIteratorImpl::ShardMergeIteratorImpl(RocksDBStore const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, std::vector<rocksdb::ColumnFamilyHandle*, std::allocator<rocksdb::ColumnFamilyHandle*> > const&, KeyValueDB::IteratorBounds)+0x252) [0x5936e5242022]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 9: (RocksDBStore::get_iterator(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, unsigned int, KeyValueDB::IteratorBounds)+0x104) [0x5936e522e354]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 10: (BlueStore::_open_db(bool, bool, bool)+0x674) [0x5936e52f8d14]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 11: (BlueStore::_open_db_and_around(bool, bool, BlueStore::alloc_recovery_policy_t, bool)+0x4c0) [0x5936e5321550]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 12: (BlueStore::_fsck(BlueStore::FSCKDepth, bool, bluestore_stats_t*)+0x1b4) [0x5936e533bfd4]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 13: main()
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 14: /usr/lib/x86_64-linux-gnu/libc.so.6(+0x2a601) [0x79d70e42a601]
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 15: __libc_start_main()
2026-12-03T07:04:45.450 INFO:teuthology.orchestra.run.trial031.stderr: 16: _start()
2026-12-03T07:04:45.451 DEBUG:teuthology.orchestra.run:got remote process result: None
2026-12-03T07:04:45.452 INFO:teuthology.orchestra.run.trial031.stderr:2026-12-03T07:04:45.443+0000 79d70d0b0ec0 -1 *** Caught signal (Aborted) **
2026-12-03T07:04:45.452 INFO:teuthology.orchestra.run.trial031.stderr: in thread 79d70d0b0ec0 thread_name:ceph-bluestore-
2026-12-03T07:04:45.452 INFO:teuthology.orchestra.run.trial031.stderr:
2026-12-03T07:04:45.452 INFO:teuthology.orchestra.run.trial031.stderr: ceph version 22.0.0-1988-g989bf485 (989bf4855e437d234d587122ec9d1490b7493d78) vampire (dev - None)
2026-12-03T07:04:45.452 INFO:teuthology.orchestra.run.trial031.stderr: 1: /usr/lib/x86_64-linux-gnu/libc.so.6(+0x45cb0) [0x79d70e445cb0]
2026-12-03T07:04:45.452 INFO:teuthology.orchestra.run.trial031.stderr: 2: pthread_kill()

</pre>

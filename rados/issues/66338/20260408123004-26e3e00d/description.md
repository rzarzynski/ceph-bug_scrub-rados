/a/yuriw-2024-05-30_20:32:29-rados-reef-release-distro-default-smithi/7734526
<pre>
2024-05-31T00:00:56.948 INFO:tasks.ceph.osd.4.smithi179.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/18.2.2-1209-g4b306633/rpm/el9/BUILD/ceph-18.2.2-1209-g4b306633/src/common/HeartbeatMap.cc: In function 'bool ceph::HeartbeatMap::_check(const ceph::heartbeat_handle_d*, const char*, ceph::coarse_mono_time)' thread 9c87640 time 2024-05-31T00:00:56.852546+0000
2024-05-31T00:00:56.948 INFO:tasks.ceph.osd.4.smithi179.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos9/DIST/centos9/MACHINE_SIZE/gigantic/release/18.2.2-1209-g4b306633/rpm/el9/BUILD/ceph-18.2.2-1209-g4b306633/src/common/HeartbeatMap.cc: 85: ceph_abort_msg("hit suicide timeout")
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: ceph version 18.2.2-1209-g4b306633 (4b306633421b1cb0f0c4372ff5d6c363d032b25c) reef (stable)
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xc6) [0x4d194c]
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: 2: (ceph::HeartbeatMap::_check(ceph::heartbeat_handle_d const*, char const*, std::chrono::time_point<ceph::coarse_mono_clock, std::chrono::duration<unsigned long, std::ratio<1l, 1000000000l> > >)+0x2a3) [0xb4e1c3]
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: 3: (ceph::HeartbeatMap::is_healthy()+0xc6) [0xb4e716]
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: 4: (OSD::handle_osd_ping(MOSDPing*)+0x105f) [0x63aaff]
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: 5: (OSD::heartbeat_dispatch(Message*)+0x1db) [0x645a4b]
2024-05-31T00:00:56.951 INFO:tasks.ceph.osd.4.smithi179.stderr: 6: ceph-osd(+0xd0335e) [0xe0b35e]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 7: (ProtocolV2::handle_message()+0xe57) [0xe39a77]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 8: (ProtocolV2::run_continuation(Ct<ProtocolV2>&)+0x39) [0xe2b489]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 9: (AsyncConnection::process()+0x686) [0xe10216]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 10: (EventCenter::process_events(unsigned int, std::chrono::duration<unsigned long, std::ratio<1l, 1000000000l> >*)+0x1cd) [0xcb6f6d]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 11: ceph-osd(+0xbaf816) [0xcb7816]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 12: /lib64/libstdc++.so.6(+0xdbad4) [0x520bad4]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 13: /lib64/libc.so.6(+0x89c02) [0x54dac02]
2024-05-31T00:00:56.952 INFO:tasks.ceph.osd.4.smithi179.stderr: 14: clone()
2024-05-31T00:00:56.962 INFO:tasks.ceph.osd.4.smithi179.stderr:2024-05-31T00:00:56.961+0000 2c6aa640 -1 *** Caught signal (Aborted) **
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: in thread 2c6aa640 thread_name:tp_osd_tp
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr:
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: ceph version 18.2.2-1209-g4b306633 (4b306633421b1cb0f0c4372ff5d6c363d032b25c) reef (stable)
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 1: /lib64/libc.so.6(+0x3e6f0) [0x548f6f0]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 2: /lib64/libc.so.6(+0x8b94c) [0x54dc94c]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 3: (ceph::HeartbeatMap::_check(ceph::heartbeat_handle_d const*, char const*, std::chrono::time_point<ceph::coarse_mono_clock, std::chrono::duration<unsigned long, std::ratio<1l, 1000000000l> > >)+0x26f) [0xb4e18f]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 4: (ceph::HeartbeatMap::clear_timeout(ceph::heartbeat_handle_d*)+0x5f) [0xb4e53f]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 5: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0x18b) [0x68291b]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 6: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x2a3) [0xb51d63]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 7: ceph-osd(+0xa4a304) [0xb52304]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 8: /lib64/libc.so.6(+0x89c02) [0x54dac02]
2024-05-31T00:00:56.963 INFO:tasks.ceph.osd.4.smithi179.stderr: 9: clone()
</pre>

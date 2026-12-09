See attached OSD log for more details.
commit 6f8e4b38103d6f519e6661acc97a47ceccf5e5fc was the latest master
Intermittent

Call stack:
 ceph version 11.1.0-6031-g205bb7e (205bb7ea94e49bb92f22727404c5de3c01ab77ff)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x80) 
[0x558fdb0640f0]
 2: (ceph::HeartbeatMap::~HeartbeatMap()+0xd1) [0x558fdb14df01]
 3: (CephContext::~CephContext()+0x428) [0x558fdb134e48]
 4: (CephContext::put()+0x173) [0x558fdb1351c3]
 5: (main()+0xdf8) [0x558fda7de0a8]
 6: (__libc_start_main()+0xf1) [0x7f4b

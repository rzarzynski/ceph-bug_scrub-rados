cluster A
version: 12.2.11
3 mons

cluster B
version: 14.2.8
5 mons

OS
centos7.6
4.19.12 kernel

cluster A:
osdmap update to 2044734 at paxos_198319177
osdmap update to 2044735 at paxos_198319273
before commit paxos_198319368 leader mon run db compaction
after commit paxos_198319368 leader mon crash

/builddir/build/BUILD/ceph-12.2.11/src/mon/OSDMonitor.cc: 364: FAILED assert(version > osdmap.epoch)
then the mon restart again with osdmap 2044733 and recreate osdmap 2044734 
xxxx-ceph-1@-1(probing).osd e2044733 crush map has features 432629239337189376, adjusting msgr requires

after peon commit paxos_198319372, osdmap last_committed change to 2044734 ,all peon mon crash

FAILED assert(version > osdmap.epoch) 2044734 < 2044735

cluster B:
osdmap update to 281164 at paxos_128099823

before commit paxos_128099858 leader mon run db compaction
after commit paxos_128099858 leader mon crash
/root/rpmbuild/BUILD/ceph-14.2.8/src/mon/OSDMonitor.cc: 636: FAILED ceph_assert(version > osdmap.epoch)

then the mon restart again with osdmap 0 and create osdmap 1
ceph-e22-1@0(leader).osd e0 do_prune lc (280436 .. 0) last_pinned 0 interval 10 last_to_pin 18446744073709551116

after peon mon, commit paxos_128099860, osdmap last_committed to 1 ,all peon mon crash


https://tracker.ceph.com/issues/56781
https://tracker.ceph.com/issues/60587
https://github.com/facebook/rocksdb/issues/5558

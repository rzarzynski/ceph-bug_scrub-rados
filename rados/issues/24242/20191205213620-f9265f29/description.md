<pre>
Thread 1 (Thread 0x7f175afb4700 (LWP 31832)):
#0  0x00007f17642dd29b in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned int, int) () from /lib64/libtcmalloc.so.4
#1  0x00007f17642dd68c in tcmalloc::ThreadCache::ListTooLong(tcmalloc::ThreadCache::FreeList*, unsigned int) () from /lib64/libtcmalloc.so.4
#2  0x00007f17657f3be6 in ceph::BackTrace::print(std::ostream&) const () from /usr/lib64/ceph/libceph-common.so.0
#3  0x0000561e32f4339a in handle_fatal_signal(int) ()
#4  <signal handler called>
#5  0x00007f17642dd29b in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned int, int) () from /lib64/libtcmalloc.so.4
#6  0x00007f17642dd68c in tcmalloc::ThreadCache::ListTooLong(tcmalloc::ThreadCache::FreeList*, unsigned int) () from /lib64/libtcmalloc.so.4
#7  0x0000561e32c34a55 in operator<<(std::ostream&, pg_shard_t const&) ()
#8  0x0000561e32ae9fb4 in std::ostream& operator<< <pg_shard_t, std::less<pg_shard_t>, std::allocator<pg_shard_t> >(std::ostream&, std::set<pg_shard_t, std::less<pg_shard_t>, std::allocator<p
g_shard_t> > const&) ()
#9  0x0000561e32accae4 in PG::sched_scrub() ()
#10 0x0000561e32a06f4f in OSD::sched_scrub() ()
#11 0x0000561e32a2fef8 in OSD::tick_without_osd_lock() ()
#12 0x0000561e32a40fa9 in Context::complete(int) ()
#13 0x00007f1765822ddb in SafeTimer::timer_thread() () from /usr/lib64/ceph/libceph-common.so.0
#14 0x00007f176582439d in SafeTimerThread::entry() () from /usr/lib64/ceph/libceph-common.so.0
#15 0x00007f1762c6add5 in start_thread () from /lib64/libpthread.so.0
#16 0x00007f1761d5bb3d in clone () from /lib64/libc.so.6
</pre>
/a/sage-2018-05-21_18:33:19-rados-wip-sage3-testing-2018-05-21-1130-distro-basic-smithi/2562909

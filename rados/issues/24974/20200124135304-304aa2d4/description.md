<pre>
#0  0x00007fe1d6e0a0b3 in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned long, int) () from /usr/lib/libtcmalloc.so.4
[Current thread is 1 (Thread 0x7fe1d1687700 (LWP 13962))]
(gdb) bt
#0  0x00007fe1d6e0a0b3 in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned long, int) () from /usr/lib/libtcmalloc.so.4
#1  0x00007fe1d6e0a16b in tcmalloc::ThreadCache::ListTooLong(tcmalloc::ThreadCache::FreeList*, unsigned long) () from /usr/lib/libtcmalloc.so.4
#2  0x00007fe1d6e1c818 in tc_deletearray () from /usr/lib/libtcmalloc.so.4
#3  0x00007fe1d8231889 in __cxa_demangle () from /usr/lib/ceph/libceph-common.so.0
#4  0x00007fe1d7dad500 in ceph::BackTrace::print(std::ostream&) const () from /usr/lib/ceph/libceph-common.so.0
#5  0x00005589602b888a in handle_fatal_signal (signum=11) at /build/ceph-13.2.0-301-gbfc94b5/src/global/signal_handler.cc:119
#6  <signal handler called>
#7  0x00007fe1d6e0a0b3 in tcmalloc::ThreadCache::ReleaseToCentralCache(tcmalloc::ThreadCache::FreeList*, unsigned long, int) () from /usr/lib/libtcmalloc.so.4
#8  0x00007fe1d6e0a16b in tcmalloc::ThreadCache::ListTooLong(tcmalloc::ThreadCache::FreeList*, unsigned long) () from /usr/lib/libtcmalloc.so.4
#9  0x00007fe1d6e1c818 in tc_deletearray () from /usr/lib/libtcmalloc.so.4
#10 0x00007fe1d7d95a07 in std::__cxx11::_List_base<ceph::buffer::ptr, std::allocator<ceph::buffer::ptr> >::_M_clear() () from /usr/lib/ceph/libceph-common.so.0
#11 0x00007fe1d7f1f48b in PosixConnectedSocketImpl::send(ceph::buffer::list&, bool) () from /usr/lib/ceph/libceph-common.so.0
#12 0x00007fe1d7ef84b6 in AsyncConnection::_try_send(bool) () from /usr/lib/ceph/libceph-common.so.0
#13 0x00007fe1d7ef9b3e in AsyncConnection::write_message(Message*, ceph::buffer::list&, bool) () from /usr/lib/ceph/libceph-common.so.0
#14 0x00007fe1d7eff389 in AsyncConnection::handle_write() () from /usr/lib/ceph/libceph-common.so.0
#15 0x00007fe1d7f1a077 in EventCenter::process_events(unsigned int, std::chrono::duration<unsigned long, std::ratio<1l, 1000000000l> >*) () from /usr/lib/ceph/libceph-common.so.0
#16 0x00007fe1d7f1c9dc in ?? () from /usr/lib/ceph/libceph-common.so.0
#17 0x00007fe1d825258f in ?? () from /usr/lib/ceph/libceph-common.so.0
#18 0x00007fe1d64696ba in start_thread (arg=0x7fe1d1687700) at pthread_create.c:333
#19 0x00007fe1d5a7841d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109
</pre>

/a/yuriw-2018-07-16_17:20:11-rados-wip-yuri4-testing-2018-07-16-1528-mimic-distro-basic-smithi/2788760/

The interesting threads seem to be
<pre>
Thread 1 (Thread 0x7f93bdc0d700 (LWP 24894)):
#0  _M_bucket_index (this=<optimized out>, __n=23, __p=0x30) at /usr/include/c++/4.8.2/bits/hashtable_policy.h:1028
#1  _M_bucket_index (this=<optimized out>, __n=0x30) at /usr/include/c++/4.8.2/bits/hashtable.h:589
#2  _M_find_before_node (__code=140272520451840, __k=@0x7f93bdc0b238: 140272520451840, __n=12, this=0x7f93cc126ee0 <held>) at /usr/include/c++/4.8.2/bits/hashtable.h:1167
#3  _M_find_node (__c=140272520451840, __key=@0x7f93bdc0b238: 140272520451840, __bkt=12, this=0x7f93cc126ee0 <held>) at /usr/include/c++/4.8.2/bits/hashtable.h:604
#4  std::__detail::_Map_base<unsigned long, std::pair<unsigned long const, std::map<int, ceph::BackTrace*, std::less<int>, std::allocator<std::pair<int const, ceph::BackTrace*> > > >, std::allocator<std::pair<unsigned long const, std::map<int, ceph::BackTrace*, std::less<int>, std::allocator<std::pair<int const, ceph::BackTrace*> > > > >, std::__detail::_Select1st, std::equal_to<unsigned long>, std::hash<unsigned long>, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<false, false, true>, true>::operator[] (
    this=this@entry=0x7f93cc126ee0 <held>, __k=@0x7f93bdc0b238: 140272520451840) at /usr/include/c++/4.8.2/bits/hashtable_policy.h:489
#5  0x00007f93c3a1c8ba in operator[] (__k=@0x7f93bdc0b238: 140272520451840, this=0x7f93cc126ee0 <held>) at /usr/include/c++/4.8.2/bits/unordered_map.h:596
#6  lockdep_will_lock (name=0x7f93cea39db8 "Throttle::lock", id=6, force_backtrace=false) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/common/lockdep.cc:278
#7  0x00007f93c374e0ba in _will_lock (this=0x7f93cea39720) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/common/Mutex.h:56
#8  Mutex::Lock (this=this@entry=0x7f93cea39720, no_lockdep=no_lockdep@entry=false) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/common/Mutex.cc:92
#9  0x00007f93c37721ea in Locker (m=..., this=<synthetic pointer>) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/common/Mutex.h:115
#10 Throttle::put (this=this@entry=0x7f93cea39700, c=c@entry=1092) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/common/Throttle.cc:226
#11 0x00007f93c37ea7e0 in DispatchQueue::dispatch_throttle_release (this=this@entry=0x7f93cea39460, msize=msize@entry=1092) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/msg/DispatchQueue.cc:138
#12 0x00007f93c37eaa32 in DispatchQueue::post_dispatch (this=this@entry=0x7f93cea39460, m=m@entry=0x7f93900015f0, msize=msize@entry=1092) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/msg/DispatchQueue.cc:59
#13 0x00007f93c37ebbc6 in DispatchQueue::entry (this=0x7f93cea39460) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/msg/DispatchQueue.cc:198
#14 0x00007f93c38d388d in DispatchQueue::DispatchThread::entry (this=<optimized out>) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/msg/DispatchQueue.h:101
#15 0x00007f93cc779dc5 in start_thread () from /lib64/libpthread.so.0
#16 0x00007f93c133a73d in clone () from /lib64/libc.so.6
</pre>
and
<pre>
Thread 11 (Thread 0x7f93ccef5880 (LWP 22266)):
#0  Option::~Option (this=0x7f93ce95c760, __in_chrg=<optimized out>) at /usr/src/debug/ceph-12.1.1-795-g788745f/src/common/options.h:13
#1  0x00007f93c39d5eb7 in _Destroy<Option> (__pointer=0x7f93ce95c760) at /usr/include/c++/4.8.2/bits/stl_construct.h:93
#2  __destroy<Option*> (__last=<optimized out>, __first=0x7f93ce95c760) at /usr/include/c++/4.8.2/bits/stl_construct.h:103
#3  _Destroy<Option*> (__last=<optimized out>, __first=<optimized out>) at /usr/include/c++/4.8.2/bits/stl_construct.h:126
#4  _Destroy<Option*, Option> (__last=0x7f93ce9611b0, __first=<optimized out>) at /usr/include/c++/4.8.2/bits/stl_construct.h:151
#5  std::vector<Option, std::allocator<Option> >::~vector (this=0x7f93c3f26de0 <rbd_options>, __in_chrg=<optimized out>) at /usr/include/c++/4.8.2/bits/stl_vector.h:415
#6  0x00007f93c127bdba in __cxa_finalize () from /lib64/libc.so.6
#7  0x00007f93c3728323 in __do_global_dtors_aux () from /usr/lib64/ceph/libceph-common.so.0
#8  0x00007ffffd259520 in ?? ()
#9  0x00007f93ccd0185a in _dl_fini () from /lib64/ld-linux-x86-64.so.2
Backtrace stopped: frame did not save the PC
</pre>
/a/sage-2017-07-28_04:13:20-rados-wip-sage-testing-distro-basic-smithi/1455329

The fini is called, so this is shutdown, but messenger is still running?  Maybe this is just sloppy shutdown?

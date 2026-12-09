<pre>
(gdb) bt
#0  0x00007f541f1599f3 in futex_wait_cancelable (private=<optimized out>, expected=0, futex_word=0x5607978c1604) at ../sysdeps/unix/sysv/linux/futex-internal.h:88
#1  __pthread_cond_wait_common (abstime=0x0, mutex=0x5607978c1548, cond=0x5607978c15d8) at pthread_cond_wait.c:502
#2  __pthread_cond_wait (cond=0x5607978c15d8, mutex=0x5607978c1548) at pthread_cond_wait.c:655
#3  0x00007f541e83086c in std::condition_variable::wait(std::unique_lock<std::mutex>&) () from /usr/lib/x86_64-linux-gnu/libstdc++.so.6
#4  0x000056078d844268 in std::condition_variable::wait<OSDShard::wait_min_pg_epoch(epoch_t)::<lambda()> > (__p=..., __lock=..., this=0x5607978c15d8) at ./src/osd/OSD.cc:9993
#5  OSDShard::wait_min_pg_epoch(unsigned int) () at ./src/osd/OSD.cc:9987
#6  0x000056078d8445f7 in OSD::<lambda(int)>::operator() (__closure=0x5607978bfaf8, r=<optimized out>) at ./src/osd/OSDMap.h:670
#7  LambdaContext<OSD::_preboot(unsigned int, unsigned int)::{lambda(int)#9}>::finish(int) () at ./src/include/Context.h:129
#8  0x000056078d869b89 in Context::complete (this=0x5607978bfaf0, r=<optimized out>) at ./src/include/Context.h:77
#9  0x000056078de101ad in Finisher::finisher_thread_entry() () at ./src/common/Finisher.cc:66
#10 0x00007f541f1536db in start_thread (arg=0x7f5415c56700) at pthread_create.c:463
#11 0x00007f541def388f in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:95
(gdb) f 5
#5  OSDShard::wait_min_pg_epoch(unsigned int) () at ./src/osd/OSD.cc:9987
9987    ./src/osd/OSD.cc: No such file or directory.
(gdb) p need
$2 = 326
</pre>
meanwhile, hte osd is at epcoh 5000 or something.

/a/sage-2020-01-12_21:37:03-rados-wip-sage-testing-2020-01-12-0621-distro-basic-smithi/4660838

Hi,
We encountered ceph osd crash when using ceph rbd. The cluster has been running for a year and a half, and this is the first time such a crash has occurred.

Crash info
<pre>
{
    "archived": "2024-05-20 05:37:04.012673",
    "backtrace": [
        "/lib64/libpthread.so.0(+0x12ce0) [0x7fdbbf097ce0]",
        "(PrimaryLogPG::get_snapset_context(hobject_t const&, bool, std::map<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, ceph::buffer::v15_2_0::list, std::less<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, ceph::buffer::v15_2_0::list> > > const*, bool)+0x410) [0x560838c9ddb0]",
        "(PrimaryLogPG::get_object_context(hobject_t const&, bool, std::map<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, ceph::buffer::v15_2_0::list, std::less<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, ceph::buffer::v15_2_0::list> > > const*)+0x33f) [0x560838c9e2ef]",
        "(PrimaryLogPG::find_object_context(hobject_t const&, std::shared_ptr<ObjectContext>*, bool, bool, hobject_t*)+0x2e4) [0x560838caa1c4]",
        "(PrimaryLogPG::do_op(boost::intrusive_ptr<OpRequest>&)+0x21bb) [0x560838cfae5b]",
        "(PrimaryLogPG::do_request(boost::intrusive_ptr<OpRequest>&, ThreadPool::TPHandle&)+0xd1c) [0x560838d02dcc]",
        "(OSD::dequeue_op(boost::intrusive_ptr<PG>, boost::intrusive_ptr<OpRequest>, ThreadPool::TPHandle&)+0x309) [0x560838b89fc9]",
        "(ceph::osd::scheduler::PGOpItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x68) [0x560838de8e78]",
        "(OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xc28) [0x560838ba74c8]",
        "(ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x5c4) [0x5608392242a4]",
        "(ShardedThreadPool::WorkThreadSharded::entry()+0x14) [0x560839227184]",
        "/lib64/libpthread.so.0(+0x81ca) [0x7fdbbf08d1ca]",
        "clone()"
    ],
    "ceph_version": "16.2.10",
    "crash_id": "2024-05-19T05:11:17.610159Z_4a7af022-07b6-4d42-a8ae-05a2e3f4ab52",
    "entity_name": "osd.62",
    "os_id": "centos",
    "os_name": "CentOS Stream",
    "os_version": "8",
    "os_version_id": "8",
    "process_name": "ceph-osd",
    "stack_sig": "36ad360f4f5a8ece756384f7d9072c85a3ff87c0de05e2bf25e33676e62674be",
    "timestamp": "2024-05-19T05:11:17.610159Z",
    "utsname_hostname": "node05",
    "utsname_machine": "x86_64",
    "utsname_release": "3.10.0-1160.45.1.el7.x86_64",
    "utsname_sysname": "Linux",
    "utsname_version": "#1 SMP Wed Oct 13 17:20:51 UTC 2021"
}
</pre>

Core file dump info
<pre>
#0  0x00007fdbbdd0ca9f in raise () from /lib64/libc.so.6
#1  0x00007fdbbdcdfe05 in abort () from /lib64/libc.so.6
#2  0x00007fdbbfbc2499 in tcmalloc::Log(tcmalloc::LogMode, char const*, int, tcmalloc::LogItem, tcmalloc::LogItem, tcmalloc::LogItem, tcmalloc::LogItem) [clone .cold.1] ()
   from /lib64/libtcmalloc.so.4
#3  0x00007fdbbfbc3d79 in (anonymous namespace)::InvalidFree(void*) () from /lib64/libtcmalloc.so.4
#4  0x0000560838fe2cb6 in boost::uuids::basic_random_generator<std::random_device>::impl::~impl (this=0x7fdb99e5c100, __in_chrg=<optimized out>)
    at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/build/boost/include/boost/uuid/random_generator.hpp:68
#5  boost::uuids::basic_random_generator<std::random_device>::~basic_random_generator (this=<synthetic pointer>, __in_chrg=<optimized out>)
    at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/build/boost/include/boost/uuid/random_generator.hpp:138
#6  uuid_d::generate_random (this=this@entry=0x7fdb9de5d7e0) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/include/uuid.h:37
#7  0x00005608391d638a in handle_fatal_signal (signum=6) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/global/signal_handler.cc:187
#8  <signal handler called>
#9  0x00007fdbbdd0ca9f in raise () from /lib64/libc.so.6
#10 0x00007fdbbdcdfe05 in abort () from /lib64/libc.so.6
#11 0x00007fdbbfbc2499 in tcmalloc::Log(tcmalloc::LogMode, char const*, int, tcmalloc::LogItem, tcmalloc::LogItem, tcmalloc::LogItem, tcmalloc::LogItem) [clone .cold.1] ()
   from /lib64/libtcmalloc.so.4
#12 0x00007fdbbfbc3d79 in (anonymous namespace)::InvalidFree(void*) () from /lib64/libtcmalloc.so.4
#13 0x0000560838d23892 in __gnu_cxx::new_allocator<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > >::deallocate (this=<optimized out>, __p=0x7fdb99e5c100) at /usr/include/c++/8/ext/new_allocator.h:116
#14 std::allocator_traits<std::allocator<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > > >::deallocate (__a=..., __n=<optimized out>, __p=0x7fdb99e5c100) at /usr/include/c++/8/bits/alloc_traits.h:462
#15 std::_Vector_base<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > >, std::allocator<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > > >::_M_deallocate (this=<optimized out>, __n=<optimized out>, __p=0x7fdb99e5c100) at /usr/include/c++/8/bits/stl_vector.h:304
#16 std::vector<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > >, std::allocator<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > > >::_M_realloc_insert<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > const&> (this=this@entry=0x7fdb9de643b0, __position=..., __position@entry=
  <error reading variable: Cannot access memory at address 0xffffffffffffffff>) at /usr/include/c++/8/bits/vector.tcc:469
#17 0x0000560838c8b300 in std::vector<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > >, std::allocator<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > > >::push_back (__x=std::vector of length 1, capacity 1 = {...}, this=0x7fdb9de643b0)
    at /usr/include/c++/8/bits/stl_iterator.h:783
#18 OSDPerfMetricQuery::get_key<DynamicPerfStats::add(OSDService const*, pg_info_t const&, OpRequest const&, unsigned long, unsigned long, utime_t const&)::{lambda(OSDPerfMetricSubKeyDescriptor const&, std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > >*)#2}&>(DynamicPerfStats::add(OSDService const*, pg_info_t const&, OpRequest const&, unsigned long, unsigned long, utime_t const&)::{lambda(OSDPerfMetricSubKeyDescriptor const&, std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > >*)#2}&, std::vector<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > >, std::allocator<std::vector<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::allocator<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > > > > >*) const (key=0x7fdb9de643b0, get_sub_key=..., this=0x5608608ed620)
    at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/mgr/OSDPerfMetricTypes.h:297
#19 DynamicPerfStats::add (latency=..., outb=48, inb=0, op=..., pg_info=..., osd=<optimized out>, this=0x56085995fc00)
    at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/DynamicPerfStats.h:165
#20 PrimaryLogPG::log_op_stats (this=<optimized out>, op=..., inb=0, outb=48) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/PrimaryLogPG.cc:4280
#21 0x0000560838c8b8f1 in PrimaryLogPG::complete_read_ctx (this=0x56085995d000, result=0, ctx=0x56087fd95200) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/PrimaryLogPG.cc:8874
#22 0x0000560838cf2b7e in PrimaryLogPG::execute_ctx (this=0x56085995d000, ctx=0x56087fd95200) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/PrimaryLogPG.cc:4122
#23 0x0000560838cfba85 in PrimaryLogPG::do_op (this=0x56085995d000, op=...) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/PrimaryLogPG.cc:2413
#24 0x0000560838d02dcc in PrimaryLogPG::do_request (this=0x56085995d000, op=..., handle=...) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/PrimaryLogPG.cc:1831
#25 0x0000560838b89fc9 in OSD::dequeue_op (this=this@entry=0x560844930000, pg=..., op=..., handle=...) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/OSD.cc:9965
#26 0x0000560838de8e78 in ceph::osd::scheduler::PGOpItem::run (this=<optimized out>, osd=0x560844930000, sdata=<optimized out>, pg=..., handle=...)
#27 0x0000560838ba74c8 in ceph::osd::scheduler::OpSchedulerItem::run (handle=..., pg=..., sdata=<optimized out>, osd=<optimized out>, this=0x7fdb9de65020)
    at /usr/include/c++/8/bits/unique_ptr.h:345
#28 OSD::ShardedOpWQ::_process (this=<optimized out>, thread_index=<optimized out>, hb=<optimized out>) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/osd/OSD.cc:11237
#29 0x00005608392242a4 in ShardedThreadPool::shardedthreadpool_worker (this=0x560844930a58, thread_index=1) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/common/WorkQueue.cc:313
#30 0x0000560839227184 in ShardedThreadPool::WorkThreadSharded::entry (this=<optimized out>) at /usr/src/debug/ceph-16.2.10-0.el8.x86_64/src/common/WorkQueue.h:637
#31 0x00007fdbbf08d1ca in start_thread () from /lib64/libpthread.so.0
#32 0x00007fdbbdcf7dd3 in clone () from /lib64/libc.so.6
</pre>

Osd logs
<pre>
2024-05-19T05:11:17.599+0000 7fdb99e60700  0 osd.62 pg_epoch: 142952 pg[12.339( v 142952'70171019 (142944'70168515,142952'70171019] local-lis/les=138990/138991 n=1980 ec=17177/1658 lis/c=138990/138990 les/c/f=138991/138992/108098 sis=138990) [62,77,36] r=0 lpr=138990 crt=142952'70171019 lcod 142952'70171018 mlcod 142952'70171018 active+clean] get_snapset_context Can't decode snapset: void SnapSet::decode(ceph::buffer::v15_2_0::list::const_iterator&) no longer understand old encoding version 3 < 93: Malformed input
2024-05-19T05:11:17.609+0000 7fdb99e60700 -1 *** Caught signal (Segmentation fault) **
 in thread 7fdb99e60700 thread_name:tp_osd_tp

 ceph version 16.2.10 (45fa1a083152e41a408d15505f594ec5f1b4fe17) pacific (stable)
 1: /lib64/libpthread.so.0(+0x12ce0) [0x7fdbbf097ce0]
</pre>

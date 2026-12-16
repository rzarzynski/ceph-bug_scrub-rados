/a/yuriw-2024-02-22_21:33:08-rados-wip-yuri8-testing-2024-02-22-0734-reef-distro-default-smithi/7571350
<pre><code class="text">
<fatal_signal>
  <tid>72</tid>
  <threadname>tp_osd_tp</threadname>
  <signo>6</signo>
  <signame>SIGABRT</signame>
  <sicode>-6</sicode>
  <stack>
    <frame>
      <ip>0x54EC54C</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>__pthread_kill_implementation</fn>
    </frame>
    <frame>
      <ip>0x549FD05</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>raise</fn>
    </frame>
    <frame>
      <ip>0x5473884</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>abort</fn>
    </frame>
    <frame>
      <ip>0x560F48</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string&lt;char, std::char_traits&lt;char&gt;, std::allocator&lt;char&gt; &gt; const&amp;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/common</dir>
      <file>assert.cc</file>
      <line>198</line>
    </frame>
    <frame>
      <ip>0xB9B309</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ceph::HeartbeatMap::_check(ceph::heartbeat_handle_d const*, char const*, std::chrono::time_point&lt;ceph::coarse_mono_clock, std::chrono::duration&lt;unsigned long, std::ratio&lt;1l, 1000000000l&gt; &gt; &gt;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/common</dir>
      <file>HeartbeatMap.cc</file>
      <line>85</line>
    </frame>
    <frame>
      <ip>0xB9B3CF</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ceph::HeartbeatMap::reset_timeout(ceph::heartbeat_handle_d*, std::chrono::duration&lt;unsigned long, std::ratio&lt;1l, 1000000000l&gt; &gt;, std::chrono::duration&lt;unsigned long, std::ratio&lt;1l, 1000000000l&gt; &gt;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/common</dir>
      <file>HeartbeatMap.cc</file>
      <line>97</line>
    </frame>
    <frame>
      <ip>0x6D8D36</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/common</dir>
      <file>WorkQueue.cc</file>
      <line>52</line>
    </frame>
    <frame>
      <ip>0x6D8D36</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>OSD::advance_pg(unsigned int, PG*, ThreadPool::TPHandle&amp;, PeeringCtx&amp;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>8934</line>
    </frame>
    <frame>
      <ip>0x6E44C6</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>OSD::dequeue_peering_evt(OSDShard*, PG*, std::shared_ptr&lt;PGPeeringEvent&gt;, ThreadPool::TPHandle&amp;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>9778</line>
    </frame>
    <frame>
      <ip>0x8D9560</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ceph::osd::scheduler::PGPeeringItem::run(OSD*, OSDShard*, boost::intrusive_ptr&lt;PG&gt;&amp;, ThreadPool::TPHandle&amp;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd/scheduler</dir>
      <file>OpSchedulerItem.cc</file>
      <line>43</line>
    </frame>
    <frame>
      <ip>0x6F98B6</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd/scheduler</dir>
      <file>OpSchedulerItem.h</file>
      <line>139</line>
    </frame>
    <frame>
      <ip>0x6F98B6</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>11189</line>
    </frame>
    <frame>
      <ip>0xBAB9AA</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ShardedThreadPool::shardedthreadpool_worker(unsigned int)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/common</dir>
      <file>WorkQueue.cc</file>
      <line>313</line>
    </frame>
    <frame>
      <ip>0xBABF13</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ShardedThreadPool::WorkThreadSharded::entry()</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/common</dir>
      <file>WorkQueue.h</file>
      <line>643</line>
    </frame>
    <frame>
      <ip>0x54EA801</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>start_thread</fn>
    </frame>
    <frame>
      <ip>0x548A313</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>clone</fn>
    </frame>
  </stack>
</fatal_signal>


<status>
  <state>FINISHED</state>
  <time>00:00:10:36.877 </time>
</status>

<error>
  <unique>0x20212</unique>
  <tid>1</tid>
  <kind>Leak_PossiblyLost</kind>
  <xwhat>
    <text>16 bytes in 1 blocks are possibly lost in loss record 339 of 6,358</text>
    <leakedbytes>16</leakedbytes>
    <leakedblocks>1</leakedblocks>
  </xwhat>
  <stack>
    <frame>
      <ip>0x48462F3</ip>
      <obj>/usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so</obj>
      <fn>operator new[](unsigned long)</fn>
      <dir>/builddir/build/BUILD/valgrind-3.21.0/coregrind/m_replacemalloc</dir>
      <file>vg_replace_malloc.c</file>
      <line>714</line>
    </frame>
    <frame>
      <ip>0xAFB86B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/include/c++/11/bits</dir>
      <file>alloc_traits.h</file>
      <line>318</line>
    </frame>
    <frame>
      <ip>0xAFB86B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/include/c++/11/bits</dir>
      <file>stl_vector.h</file>
      <line>346</line>
    </frame>
    <frame>
      <ip>0xAFB86B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>void std::vector&lt;bluefs_extent_t, mempool::pool_allocator&lt;(mempool::pool_index_t)15, bluefs_extent_t&gt; &gt;::_M_realloc_insert&lt;bluefs_extent_t&gt;(__gnu_cxx::__normal_iterator&lt;bluefs_extent_t*, std::vector&lt;bluefs_extent_t, mempool::pool_allocator&lt;(mempool::pool_index_t)15, bluefs_extent_t&gt; &gt; &gt;, bluefs_extent_t&amp;&amp;)</fn>
      <dir>/usr/include/c++/11/bits</dir>
      <file>vector.tcc</file>
      <line>440</line>
    </frame>
    <frame>
      <ip>0xAFB912</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>bluestore_pextent_t&amp; std::vector&lt;bluestore_pextent_t, mempool::pool_allocator&lt;(mempool::pool_index_t)5, bluestore_pextent_t&gt; &gt;::emplace_back&lt;bluestore_pextent_t&gt;(bluestore_pextent_t&amp;&amp;)</fn>
      <dir>/usr/include/c++/11/bits</dir>
      <file>vector.tcc</file>
      <line>121</line>
    </frame>
    <frame>
      <ip>0xADB63B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>14965</line>
    </frame>
    <frame>
      <ip>0xADB63B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>bluestore_types.h</file>
      <line>703</line>
    </frame>
    <frame>
      <ip>0xADB63B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>bluestore_types.h</file>
      <line>744</line>
    </frame>
    <frame>
      <ip>0xADB63B</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>BlueStore::_do_write_small(BlueStore::TransContext*, boost::intrusive_ptr&lt;BlueStore::Collection&gt;&amp;, boost::intrusive_ptr&lt;BlueStore::Onode&gt;&amp;, unsigned long, unsigned long, ceph::buffer::v15_2_0::list::iterator&amp;, BlueStore::WriteContext*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>14962</line>
    </frame>
    <frame>
      <ip>0xADBCD4</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>BlueStore::_do_write_data(BlueStore::TransContext*, boost::intrusive_ptr&lt;BlueStore::Collection&gt;&amp;, boost::intrusive_ptr&lt;BlueStore::Onode&gt;&amp;, unsigned long, unsigned long, ceph::buffer::v15_2_0::list&amp;, BlueStore::WriteContext*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>15969</line>
    </frame>
    <frame>
      <ip>0xADFCC2</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>BlueStore::_do_write(BlueStore::TransContext*, boost::intrusive_ptr&lt;BlueStore::Collection&gt;&amp;, boost::intrusive_ptr&lt;BlueStore::Onode&gt;&amp;, unsigned long, unsigned long, ceph::buffer::v15_2_0::list&amp;, unsigned int)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>16173</line>
    </frame>
    <frame>
      <ip>0xAE08F7</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>BlueStore::_write(BlueStore::TransContext*, boost::intrusive_ptr&lt;BlueStore::Collection&gt;&amp;, boost::intrusive_ptr&lt;BlueStore::Onode&gt;&amp;, unsigned long, unsigned long, ceph::buffer::v15_2_0::list&amp;, unsigned int)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>16244</line>
    </frame>
    <frame>
      <ip>0xAD2196</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>BlueStore::_txc_add_transaction(BlueStore::TransContext*, ceph::os::Transaction*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>14429</line>
    </frame>
    <frame>
      <ip>0xAD31D2</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>BlueStore::queue_transactions(boost::intrusive_ptr&lt;ObjectStore::CollectionImpl&gt;&amp;, std::vector&lt;ceph::os::Transaction, std::allocator&lt;ceph::os::Transaction&gt; &gt;&amp;, boost::intrusive_ptr&lt;TrackedOp&gt;, ThreadPool::TPHandle*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os/bluestore</dir>
      <file>BlueStore.cc</file>
      <line>14174</line>
    </frame>
    <frame>
      <ip>0x66F3F7</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>ObjectStore::queue_transaction(boost::intrusive_ptr&lt;ObjectStore::CollectionImpl&gt;&amp;, ceph::os::Transaction&amp;&amp;, boost::intrusive_ptr&lt;TrackedOp&gt;, ThreadPool::TPHandle*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/os</dir>
      <file>ObjectStore.h</file>
      <line>229</line>
    </frame>
    <frame>
      <ip>0x6D20F7</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>OSD::handle_osd_map(MOSDMap*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>8355</line>
    </frame>
    <frame>
      <ip>0x6C72E7</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>OSD::ms_dispatch(Message*)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>7367</line>
    </frame>
    <frame>
      <ip>0x673E0A</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>Dispatcher::ms_dispatch2(boost::intrusive_ptr&lt;Message&gt; const&amp;)</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/msg</dir>
      <file>Dispatcher.h</file>
      <line>124</line>
    </frame>
    <frame>
      <ip>0xE409E1</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/msg</dir>
      <file>Messenger.h</file>
      <line>715</line>
    </frame>
    <frame>
      <ip>0xE409E1</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>DispatchQueue::entry()</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/msg</dir>
      <file>DispatchQueue.cc</file>
      <line>201</line>
    </frame>
    <frame>
      <ip>0xCEEC80</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>DispatchQueue::DispatchThread::entry()</fn>
      <dir>/usr/src/debug/ceph-18.2.1-638.g055f1d8d.el9.x86_64/src/msg</dir>
      <file>DispatchQueue.h</file>
      <line>101</line>
    </frame>
    <frame>
      <ip>0x54EA801</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>start_thread</fn>
    </frame>
    <frame>
      <ip>0x548A313</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>clone</fn>
    </frame>
  </stack>
</error>
</code></pre>


Also in this failure were monitor leaks as tracked in https://tracker.ceph.com/issues/61774.
<pre><code class="text">
$ /a/yuriw-2024-02-22_21:33:08-rados-wip-yuri8-testing-2024-02-22-0734-reef-distro-default-smithi/7571350$ cat teuthology.log | grep "Exit "
2024-02-23T03:47:07.826 INFO:tasks.ceph.osd.6.smithi118.stderr:==00:00:10:38.516 34930== Exit program on first error (--exit-on-first-error=yes)
2024-02-23T03:52:20.384 INFO:tasks.ceph.mon.c.smithi033.stderr:==00:00:16:09.941 34675== Exit program on first error (--exit-on-first-error=yes)
2024-02-23T03:52:20.414 INFO:tasks.ceph.mon.b.smithi118.stderr:==00:00:16:09.951 34309== Exit program on first error (--exit-on-first-error=yes)
2024-02-23T03:52:25.812 INFO:tasks.ceph.mon.a.smithi033.stderr:==00:00:16:15.369 34672== Exit program on first error (--exit-on-first-error=yes)
</code></pre>

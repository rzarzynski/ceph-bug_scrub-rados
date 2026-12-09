Seen in 2 jobs of lflores-2026-11-10_03:03:20-rados-wip-lflores-testing-3-2026-11-09-2115-distro-default-gibba:
* https://pulpito.ceph.com/lflores-2026-11-10_03:03:20-rados-wip-lflores-testing-3-2026-11-09-2115-distro-default-gibba/738498/
* https://pulpito.ceph.com/lflores-2026-11-10_03:03:20-rados-wip-lflores-testing-3-2026-11-09-2115-distro-default-gibba/738664/

<pre>
<error>
  <unique>0x3a13b</unique>
  <tid>1</tid>
  <kind>Leak_DefinitelyLost</kind>
  <xwhat>
    <text>655,360 bytes in 5 blocks are definitely lost in loss record 967 of 967</text>
    <leakedbytes>655360</leakedbytes>
    <leakedblocks>5</leakedblocks>
  </xwhat>
  <stack>
    <frame>
      <ip>0x63BB87E</ip>
      <obj>/usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so</obj>
      <fn>malloc</fn>
      <dir>/builddir/build/BUILD/valgrind-3.26.0/coregrind/m_replacemalloc</dir>
      <file>vg_replace_malloc.c</file>
      <line>447</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>allocate</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/boost/boost/context</dir>
      <file>fixedsize_stack.hpp</file>
      <line>57</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>create_control_block&lt;boost::coroutines2::detail::push_coroutine&lt;void&gt;::control_block, boost::context::basic_fixedsize_stack&lt;boost::context::stack_traits&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/boost/boost/coroutine2/detail</dir>
      <file>create_control_block.ipp</file>
      <line>32</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>push_coroutine&lt;boost::context::basic_fixedsize_stack&lt;boost::context::stack_traits&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/boost/boost/coroutine2/detail</dir>
      <file>push_coroutine.ipp</file>
      <line>158</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>push_coroutine&lt;PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/boost/boost/coroutine2/detail</dir>
      <file>push_coroutine.ipp</file>
      <line>153</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>_Construct&lt;boost::coroutines2::detail::push_coroutine&lt;void&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_construct.h</file>
      <line>119</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>construct&lt;boost::coroutines2::detail::push_coroutine&lt;void&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>alloc_traits.h</file>
      <line>706</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>_Sp_counted_ptr_inplace&lt;PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>shared_ptr_base.h</file>
      <line>607</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>__shared_count&lt;boost::coroutines2::detail::push_coroutine&lt;void&gt;, std::allocator&lt;void&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>shared_ptr_base.h</file>
      <line>969</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>__shared_ptr&lt;std::allocator&lt;void&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>shared_ptr_base.h</file>
      <line>1713</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>shared_ptr&lt;std::allocator&lt;void&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>shared_ptr.h</file>
      <line>463</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>make_shared&lt;boost::coroutines2::detail::push_coroutine&lt;void&gt;, PrimaryLogPG::do_op(OpRequestRef&amp;, ThreadPool::TPHandle*)::&lt;lambda(yield_token_t&amp;)&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>shared_ptr.h</file>
      <line>1008</line>
    </frame>
    <frame>
      <ip>0x470BEFD</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>PrimaryLogPG::do_op(boost::intrusive_ptr&lt;OpRequest&gt;&amp;, ThreadPool::TPHandle*)</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/osd</dir>
      <file>PrimaryLogPG.cc</file>
      <line>2868</line>
    </frame>
    <frame>
      <ip>0x463A28E</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>OSD::dequeue_op(boost::intrusive_ptr&lt;PG&gt;, boost::intrusive_ptr&lt;OpRequest&gt;, ThreadPool::TPHandle&amp;)</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>10062</line>
    </frame>
    <frame>
      <ip>0x488C498</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>ceph::osd::scheduler::PGOpItem::run(OSD*, OSDShard*, boost::intrusive_ptr&lt;PG&gt;&amp;, ThreadPool::TPHandle&amp;)</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/osd/scheduler</dir>
      <file>OpSchedulerItem.cc</file>
      <line>29</line>
    </frame>
    <frame>
      <ip>0x4667612</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>run</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/osd/scheduler</dir>
      <file>OpSchedulerItem.h</file>
      <line>142</line>
    </frame>
    <frame>
      <ip>0x4667612</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>OSD::ShardedOpWQ::_process(unsigned int, unsigned int, ceph::heartbeat_handle_d*)</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/osd</dir>
      <file>OSD.cc</file>
      <line>11490</line>
    </frame>
    <frame>
      <ip>0x4C0B262</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>ShardedThreadPool::shardedthreadpool_worker(unsigned int, unsigned int)</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/common</dir>
      <file>WorkQueue.cc</file>
      <line>346</line>
    </frame>
    <frame>
      <ip>0x4C0BD16</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>ShardedThreadPool::WorkThreadSharded::entry()</fn>
      <dir>/usr/src/debug/ceph-22.0.0-635.g89e00bc9.el10.x86_64/src/common</dir>
      <file>WorkQueue.h</file>
      <line>665</line>
    </frame>
    <frame>
      <ip>0x70888BE</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>start_thread</fn>
    </frame>
    <frame>
      <ip>0x70F9263</ip>
      <obj>/usr/lib64/libc.so.6</obj>
      <fn>clone</fn>
    </frame>
  </stack>
</pre>

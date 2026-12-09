<pre>
<error>
  <unique>0x6039fd</unique>
  <tid>1</tid>
  <kind>Leak_DefinitelyLost</kind>
  <xwhat>
    <text>560 bytes in 1 blocks are definitely lost in loss record 25 of 33</text>
    <leakedbytes>560</leakedbytes>
    <leakedblocks>1</leakedblocks>
  </xwhat>
  <stack>
    <frame>
      <ip>0x4C35C93</ip>
      <obj>/usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so</obj>
      <fn>operator new[](unsigned long)</fn>
      <dir>/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc</dir>
      <file>vg_replace_malloc.c</file>
      <line>431</line>
    </frame>
    <frame>
      <ip>0x8E3876</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>PrimaryLogPG::do_proxy_chunked_read(boost::intrusive_ptr&lt;OpRequest&gt;, std::shared_ptr&lt;ObjectContext&gt;, int, unsigned long, unsigned long, unsigned long, unsigned long, bool)</fn>
      <dir>/usr/src/debug/ceph-17.0.0-9013.gce5aedd8.el8.x86_64/src/osd</dir>
      <file>PrimaryLogPG.cc</file>
      <line>3799</line>
    </frame>
    <frame>
      <ip>0x9394F4</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>PrimaryLogPG::do_proxy_chunked_op(boost::intrusive_ptr&lt;OpRequest&gt;, hobject_t const&amp;, std::shared_ptr&lt;ObjectContext&gt;, bool)</fn>
      <dir>/usr/src/debug/ceph-17.0.0-9013.gce5aedd8.el8.x86_64/src/osd</dir>
      <file>PrimaryLogPG.cc</file>
      <line>3322</line>
    </frame>
    <frame>
      <ip>0x93A91F</ip>
      <obj>/usr/bin/ceph-osd</obj>
      <fn>PrimaryLogPG::maybe_handle_manifest_detail(boost::intrusive_ptr&lt;OpRequest&gt;, bool, std::shared_ptr&lt;ObjectContext&gt;)</fn>
      <dir>/usr/src/debug/ceph-17.0.0-9013.gce5aedd8.el8.x86_64/src/osd</dir>
      <file>PrimaryLogPG.cc</file>
      <line>2570</line>
    </frame>
    <frame>
</pre>


/ceph/teuthology-archive/yuriw-2021-11-15_19:24:05-rados-wip-yuri8-testing-2021-11-15-0845-distro-basic-smithi/6504286/remote/smithi053/log/valgrind/osd.2.log.gz

Seen in fs suite

- https://pulpito.ceph.com/yuriw-2025-06-30_19:30:22-fs-squid-release-distro-default-smithi/8359658/

<pre>
<error>
  <unique>0xe5538</unique>
  <tid>1</tid>
  <threadname>ceph-mon</threadname>
  <kind>Leak_StillReachable</kind>
  <xwhat>
    <text>8 bytes in 1 blocks are still reachable in loss record 2 of 180</text>
    <leakedbytes>8</leakedbytes>
    <leakedblocks>1</leakedblocks>
  </xwhat>
  <stack>
    <frame>
      <ip>0x484A2F3</ip>
      <obj>/usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so</obj>
      <fn>operator new[](unsigned long)</fn>
    </frame>
    <frame>
      <ip>0x7574E5</ip>
      <obj>/usr/bin/ceph-mon</obj>
      <fn>rocksdb::ObjectLibrary::AddFactoryEntry(char const*, std::unique_ptr&lt;rocksdb::ObjectLibrary::Entry, std::default_delete&lt;rocksdb::ObjectLibrary::Entry&gt; &gt;&amp;&amp;)</fn>
      <dir>/usr/include/c++/11/ext</dir>
      <file>new_allocator.h</file>
      <line>127</line>
    </frame>
    <frame>
      <ip>0x335AA6</ip>
      <obj>/usr/bin/ceph-mon</obj>
      <fn>UnknownInlinedFun</fn>
      <dir>./obj-x86_64-linux-gnu/src/rocksdb/./src/rocksdb/include/rocksdb/utilities</dir>
      <file>object_registry.h</file>
      <line>256</line>
    </frame>
    <frame>
      <ip>0x335AA6</ip>
      <obj>/usr/bin/ceph-mon</obj>
      <fn>__static_initialization_and_destruction_0(int, int) [clone .constprop.62]</fn>
      <dir>./obj-x86_64-linux-gnu/src/rocksdb/./src/rocksdb/env</dir>
      <file>fs_posix.cc</file>
      <line>1283</line>
    </frame>
    <frame>
      <ip>0x358B9F</ip>
      <obj>/usr/bin/ceph-mon</obj>
      <fn>_sub_I_65535_0.0</fn>
    </frame>
</pre>

Seems similar to https://tracker.ceph.com/issues/61774 (for which the change has been merged a while ago).

/a/skanta-2026-10-17_23:23:20-rados-wip-bharath4-testing-20261016.224944-main-distro-default-trial/650853

Although the cause of the failure was a Leak_StillReachable CRYPTO_malloc in vgpreload_memcheck-amd64-linux.so 

if you look in teuthology.log and look at the first failure this points at osd.6

026-10-18T01:08:52.430 INFO:tasks.ceph.osd.6.trial088.stderr:2026-10-18T01:08:52.425+0000 b9276c0 -1 received  signal: Terminated from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --soname-synonyms=somalloc=*tcmalloc* --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --gen-suppressions=all --xml=yes --xml-file=/var/log/ceph/valgrind/osd.6.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 6  (PID: 29325) UID: 0
2026-10-18T01:08:52.430 INFO:tasks.ceph.osd.6.trial088.stderr:2026-10-18T01:08:52.425+0000 b9276c0 -1 osd.6 44 *** Got signal Terminated ***

Looking at the osd.6 log here:

remote/trial088/log/valgrind/osd.6.log.gz

error>
  <unique>0x89e5</unique>
  <tid>1</tid>
  <kind>InvalidRead</kind>
  <what>Invalid read of size 8</what>
  <stack>
    <frame>
      <ip>0x4FF2751</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>should_gather&lt;30, 1&gt;</fn>
      <dir>/usr/src/debug/ceph-21.3.0-4427.g0f0136d4.el10.x86_64/src/log</dir>
      <file>SubsystemMap.h</file>
      <line>86</line>
    </frame>
    <frame>
      <ip>0x4FF2751</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>operator()&lt;ceph::common::CephContext*, ceph_subsys_id_t, int&gt;</fn>
      <dir>/usr/src/debug/ceph-21.3.0-4427.g0f0136d4.el10.x86_64/src/msg/async</dir>
      <file>AsyncConnection.cc</file>
      <line>741</line>
    </frame>
    <frame>
      <ip>0x4FF2751</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>AsyncConnection::mark_down()</fn>
      <dir>/usr/src/debug/ceph-21.3.0-4427.g0f0136d4.el10.x86_64/src/msg/async</dir>
      <file>AsyncConnection.cc</file>
      <line>741</line>
    </frame>
    <frame>
      <ip>0x4DBC506</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>MonConnection::~MonConnection()</fn>
      <dir>/usr/src/debug/ceph-21.3.0-4427.g0f0136d4.el10.x86_64/src/mon</dir>
      <file>MonClient.cc</file>
      <line>1906</line>
    </frame>
    <frame>
      <ip>0x55202DA</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>~pair</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_pair.h</file>
      <line>284</line>
    </frame>
    <frame>
      <ip>0x55202DA</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>destroy_at&lt;std::pair&lt;const entity_addrvec_t, MonConnection&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_construct.h</file>
      <line>88</line>
    </frame>
    <frame>
      <ip>0x55202DA</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>destroy&lt;std::pair&lt;const entity_addrvec_t, MonConnection&gt; &gt;</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>alloc_traits.h</file>
      <line>599</line>
    </frame>
    <frame>
      <ip>0x55202DA</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>_M_destroy_node</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_tree.h</file>
      <line>621</line>
    </frame>
    <frame>
      <ip>0x55202DA</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>_M_drop_node</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_tree.h</file>
      <line>629</line>
    </frame>
    <frame>
      <ip>0x55202DA</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>std::_Rb_tree&lt;entity_addrvec_t, std::pair&lt;entity_addrvec_t const, MonConnection&gt;, std::_Select1st&lt;std::pair&lt;entity_addrvec_t const, MonConnection&gt; &gt;, std::less&lt;entity_addrvec_t&gt;, std
::allocator&lt;std::pair&lt;entity_addrvec_t const, MonConnection&gt; &gt; &gt;::_M_erase(std::_Rb_tree_node&lt;std::pair&lt;entity_addrvec_t const, MonConnection&gt; &gt;*) [clone .isra.0]</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_tree.h</file>
      <line>1934</line>
    </frame>
    <frame>
      <ip>0x4DACA02</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>_M_erase</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_tree.h</file>
      <line>1932</line>
    </frame>
  <frame>
      <ip>0x4DACA02</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>~_Rb_tree</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_tree.h</file>
      <line>982</line>
    </frame>
    <frame>
      <ip>0x4DACA02</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>~map</fn>
      <dir>/usr/include/c++/14/bits</dir>
      <file>stl_map.h</file>
      <line>314</line>
    </frame>
    <frame>
      <ip>0x4DACA02</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>MonClient::~MonClient()</fn>
      <dir>/usr/src/debug/ceph-21.3.0-4427.g0f0136d4.el10.x86_64/src/mon</dir>
      <file>MonClient.cc</file>
      <line>103</line>
    </frame>
    <frame>
      <ip>0x44F79E7</ip>
      <obj>/usr/bin/ceph-osd-classic</obj>
      <fn>main</fn>
      <dir>/usr/src/debug/ceph-21.3.0-4427.g0f0136d4.el10.x86_64/src</dir>
      <file>ceph_osd.cc</file>
      <line>707</line>
    </frame>
  </stack>
  <auxwhat>Address 0x88c2240 is 192 bytes inside a block of size 2,032 free'd</auxwhat>
  <stack>
    <frame>
      <ip>0x635BE56</ip>
      <obj>/usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so</obj>
      <fn>operator delete[](void*, unsigned long)</fn>
      <dir>/builddir/build/BUILD/valgrind-3.26.0/coregrind/m_replacemalloc</dir>
      <file>vg_replace_malloc.c</file>
      <line>1447</line>
    </frame>

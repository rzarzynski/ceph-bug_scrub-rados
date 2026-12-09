<pre>
2021-03-11T08:33:46.648 INFO:tasks.ceph.osd.7.gibba044.stderr:2021-03-11T08:33:46.642+0000 14c71700 -1 osd.7 574 *** Got signal Terminated ***
2021-03-11T08:33:46.859 INFO:tasks.ceph.osd.7.gibba044.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-1720-g42c01f0c/rpm/el8/BUILD/ceph-17.0.0-1720-g42c01f0c/src/osd/OSD.cc: In function 'int OSD::shutdown()' thread 14c71700 time 2021-03-11T08:33:46.844465+0000
2021-03-11T08:33:46.860 INFO:tasks.ceph.osd.7.gibba044.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-1720-g42c01f0c/rpm/el8/BUILD/ceph-17.0.0-1720-g42c01f0c/src/osd/OSD.cc: 4292: ceph_abort_msg("abort() called")
2021-03-11T08:33:46.874 INFO:tasks.ceph.osd.7.gibba044.stderr: ceph version 17.0.0-1720-g42c01f0c (42c01f0c3932f7a9157797013e5db2e03d9c1fd9) quincy (dev)
2021-03-11T08:33:46.875 INFO:tasks.ceph.osd.7.gibba044.stderr: 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xe5) [0x670168]
2021-03-11T08:33:46.875 INFO:tasks.ceph.osd.7.gibba044.stderr: 2: (OSD::shutdown()+0x131e) [0x785e5e]
2021-03-11T08:33:46.875 INFO:tasks.ceph.osd.7.gibba044.stderr: 3: (OSD::handle_signal(int)+0x124) [0x786254]
2021-03-11T08:33:46.876 INFO:tasks.ceph.osd.7.gibba044.stderr: 4: (SignalHandler::entry()+0x5f8) [0xdadd58]
2021-03-11T08:33:46.876 INFO:tasks.ceph.osd.7.gibba044.stderr: 5: (Thread::_entry_func(void*)+0xd) [0xde7a1d]
2021-03-11T08:33:46.876 INFO:tasks.ceph.osd.7.gibba044.stderr: 6: /lib64/libpthread.so.0(+0x82de) [0xca2c2de]
2021-03-11T08:33:46.876 INFO:tasks.ceph.osd.7.gibba044.stderr: 7: clone()
</pre>

/a/nojha-2021-03-11_01:02:46-rados-wip-cc-weight-distro-basic-gibba/5954664

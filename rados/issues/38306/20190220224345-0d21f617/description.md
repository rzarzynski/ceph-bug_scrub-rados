Run: http://pulpito.ceph.com/teuthology-2019-02-13_02:25:02-upgrade:luminous-x-mimic-distro-basic-smithi/
Job: ['3581975']
Logs: http://qa-proxy.ceph.com/teuthology/teuthology-2019-02-13_02:25:02-upgrade:luminous-x-mimic-distro-basic-smithi/3581975/teuthology.log

<pre>
2019-02-13T05:18:47.755 INFO:teuthology.orchestra.run.smithi199.stderr:2019-02-13 05:18:47.752 7f89be630700 -1 WARNING: all dangerous and experimental features are enabled.
2019-02-13T05:18:47.914 INFO:tasks.ceph.mon.a.smithi199.stderr:*** Caught signal (Segmentation fault) **
2019-02-13T05:18:47.914 INFO:tasks.ceph.mon.a.smithi199.stderr: in thread 7fc99572c700 thread_name:OpHistorySvc
2019-02-13T05:18:47.915 INFO:tasks.ceph.mon.a.smithi199.stderr: ceph version 13.2.4-368-g3f49d9c (3f49d9c31fca42796686460d6ccad3143c11507e) mimic (stable)
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 1: (()+0x4bcd80) [0x55e609678d80]
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 2: (()+0x12890) [0x7fc99d998890]
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 3: (intrusive_ptr_release(RefCountedObject const*)+0xb8) [0x7fc99e114548]
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 4: (MonOpRequest::~MonOpRequest()+0x43) [0x55e60946c493]
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 5: (std::_Rb_tree<std::pair<double, boost::intrusive_ptr<TrackedOp> >, std::pair<double, boost::intrusive_ptr<TrackedOp> >, std::_Identity<std::pair<double, boost::intrusive_ptr<TrackedOp> > >, std::less<std::pair<double, boost::intrusive_ptr<TrackedOp> > >, std::allocator<std::pair<double, boost::intrusive_ptr<TrackedOp> > > >::_M_erase_aux(std::_Rb_tree_const_iterator<std::pair<double, boost::intrusive_ptr<TrackedOp> > >)+0xaa) [0x7fc99e03900a]
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 6: (OpHistory::cleanup(utime_t)+0x31d) [0x7fc99e034b5d]
2019-02-13T05:18:47.916 INFO:tasks.ceph.mon.a.smithi199.stderr: 7: (OpHistory::_insert_delayed(utime_t const&, boost::intrusive_ptr<TrackedOp>)+0x231) [0x7fc99e0358b1]
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr: 8: (OpHistoryServiceThread::entry()+0x109) [0x7fc99e035dc9]
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr: 9: (()+0x76db) [0x7fc99d98d6db]
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr: 10: (clone()+0x3f) [0x7fc99c06088f]
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr:2019-02-13 05:18:47.912 7fc99572c700 -1 *** Caught signal (Segmentation fault) **
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr: in thread 7fc99572c700 thread_name:OpHistorySvc
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr:
2019-02-13T05:18:47.917 INFO:tasks.ceph.mon.a.smithi199.stderr: ceph version 13.2.4-368-g3f49d9c (3f49d9c31fca42796686460d6ccad3143c11507e) mimic (stable)
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 1: (()+0x4bcd80) [0x55e609678d80]
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 2: (()+0x12890) [0x7fc99d998890]
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 3: (intrusive_ptr_release(RefCountedObject const*)+0xb8) [0x7fc99e114548]
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 4: (MonOpRequest::~MonOpRequest()+0x43) [0x55e60946c493]
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 5: (std::_Rb_tree<std::pair<double, boost::intrusive_ptr<TrackedOp> >, std::pair<double, boost::intrusive_ptr<TrackedOp> >, std::_Identity<std::pair<double, boost::intrusive_ptr<TrackedOp> > >, std::less<std::pair<double, boost::intrusive_ptr<TrackedOp> > >, std::allocator<std::pair<double, boost::intrusive_ptr<TrackedOp> > > >::_M_erase_aux(std::_Rb_tree_const_iterator<std::pair<double, boost::intrusive_ptr<TrackedOp> > >)+0xaa) [0x7fc99e03900a]
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 6: (OpHistory::cleanup(utime_t)+0x31d) [0x7fc99e034b5d]
2019-02-13T05:18:47.918 INFO:tasks.ceph.mon.a.smithi199.stderr: 7: (OpHistory::_insert_delayed(utime_t const&, boost::intrusive_ptr<TrackedOp>)+0x231) [0x7fc99e0358b1]
2019-02-13T05:18:47.919 INFO:tasks.ceph.mon.a.smithi199.stderr: 8: (OpHistoryServiceThread::entry()+0x109) [0x7fc99e035dc9]
2019-02-13T05:18:47.919 INFO:tasks.ceph.mon.a.smithi199.stderr: 9: (()+0x76db) [0x7fc99d98d6db]
2019-02-13T05:18:47.919 INFO:tasks.ceph.mon.a.smithi199.stderr: 10: (clone()+0x3f) [0x7fc99c06088f]
2019-02-13T05:18:47.919 INFO:tasks.ceph.mon.a.smithi199.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
2019-02-13T05:18:47.919 INFO:tasks.ceph.mon.a.smithi199.stderr:
2019-02-13T05:18:47.938 INFO:tasks.ceph.mon.a.smithi199.stderr:     0> 2019-02-13 05:18:47.912 7fc99572c700 -1 *** Caught signal (Segmentation fault) **
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr: in thread 7fc99572c700 thread_name:OpHistorySvc
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr:
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr: ceph version 13.2.4-368-g3f49d9c (3f49d9c31fca42796686460d6ccad3143c11507e) mimic (stable)
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr: 1: (()+0x4bcd80) [0x55e609678d80]
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr: 2: (()+0x12890) [0x7fc99d998890]
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr: 3: (intrusive_ptr_release(RefCountedObject const*)+0xb8) [0x7fc99e114548]
2019-02-13T05:18:47.939 INFO:tasks.ceph.mon.a.smithi199.stderr: 4: (MonOpRequest::~MonOpRequest()+0x43) [0x55e60946c493]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: 5: (std::_Rb_tree<std::pair<double, boost::intrusive_ptr<TrackedOp> >, std::pair<double, boost::intrusive_ptr<TrackedOp> >, std::_Identity<std::pair<double, boost::intrusive_ptr<TrackedOp> > >, std::less<std::pair<double, boost::intrusive_ptr<TrackedOp> > >, std::allocator<std::pair<double, boost::intrusive_ptr<TrackedOp> > > >::_M_erase_aux(std::_Rb_tree_const_iterator<std::pair<double, boost::intrusive_ptr<TrackedOp> > >)+0xaa) [0x7fc99e03900a]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: 6: (OpHistory::cleanup(utime_t)+0x31d) [0x7fc99e034b5d]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: 7: (OpHistory::_insert_delayed(utime_t const&, boost::intrusive_ptr<TrackedOp>)+0x231) [0x7fc99e0358b1]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: 8: (OpHistoryServiceThread::entry()+0x109) [0x7fc99e035dc9]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: 9: (()+0x76db) [0x7fc99d98d6db]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: 10: (clone()+0x3f) [0x7fc99c06088f]
2019-02-13T05:18:47.940 INFO:tasks.ceph.mon.a.smithi199.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
</pre>

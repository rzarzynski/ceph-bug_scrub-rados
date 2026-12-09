<pre>
Seq15's stage member in src/common/io_exerciser/IoSequence.h has no initializer, and
the Seq15 constructor does not set it, so a new Seq15 starts at whatever stage the
reused heap memory holds. In a long run with --parallel 4, one object's Seq15 issued
Create, Barrier, Swap, Truncate and ceph_test_rados_io_sequence aborted:

    src/common/io_exerciser/ObjectModel.cc: 153: FAILED ceph_assert(primary_created)
     4: ceph::io_exerciser::ObjectModel::applyIoOp(ceph::io_exerciser::IoOp&)
     5: ceph::io_exerciser::RadosIo::applyIoOp(ceph::io_exerciser::IoOp&)
     6: ceph::io_sequence::tester::TestObject::next()

Starting at SWAP_TO_PRIMARY swaps to the secondary object, which was never created, and
then truncates it. Starting at WRITE_SECONDARY, COPY_FROM_SECONDARY or READ_SECONDARY
also aborts; other stages silently skip part of the sequence. It depends on heap reuse,
so it is rare and not reproducible from the seed. valgrind shows it on a dry run:

    valgrind bin/ceph_test_rados_io_sequence --dryrun --sequence 15,16 --pool <pool>
    Conditional jump or move depends on uninitialised value(s)
       at Seq15::_next() (IoSequence.cc)
     Uninitialised value was created by a heap allocation

Fix: initialise stage to WRITE_PRIMARY.
</pre>

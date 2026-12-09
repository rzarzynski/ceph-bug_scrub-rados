Run: skanta-2026-10-12_16:15:49-rados-wip-bharath5-testing-20261012.095720-main-distro-default-trial

Job:  628557

Path: /a/skanta-2026-10-12_16:15:49-rados-wip-bharath5-testing-20261012.095720-main-distro-default-trial/628557

SHA:  b5b05d80aff35c605a6626656d6205743f858a03

Desc: rados/thrash-erasure-code-overwrites (ec_optimizations_off, fastread, osd-delay,
      more-async-partial-recovery, rocky_10)

QA tracker: https://tracker.ceph.com/issues/81635

h3. Symptom

osd.2 aborted in BlueStore while applying an EC sub-write. Teuthology then failed with a timeout on osd dump.

<pre>
bluestore(/var/lib/ceph/osd/ceph-2) _txc_add_transaction error (2) No such file or directory not handled on operation 15 (op 0, counting from 0)
BlueStore.cc: 16786: ceph_abort_msg("unexpected error")
 4: (ECLegacy::ECBackendL::handle_sub_write(...))
 5: (ECLegacy::ECBackendL::_handle_message(...))
</pre>

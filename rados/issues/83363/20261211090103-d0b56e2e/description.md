<pre>
In https://github.com/ceph/ceph/pull/72643 (pools over zones), an optimized EC pool can change num_zones. If num_zones
drops and rises again while partial writes are in flight, a nonprimary shard asserts during peering:

  ./src/osd/PeeringState.cc: 8616: FAILED ceph_assert(ps->info.last_update >= pwlc.first)
   in PeeringState::Stray::react(const MInfoRec&)

Seen in https://pulpito.ceph.com/aainscow-2026-11-20_08:09:56-rados:thrash-erasure-code-stretch-wip-aainscow-stretch-fixpack-261119-distro-default-smithi/774990/
(num-zones-flip thrasher, isa k=2 m=1, num_zones 2), 1 of the 12 num_zones-flip jobs with EC optimizations in that run.
PG 3.e, shards 0-2 in one zone and 3-5 in the other, nonprimary shards 1 and 4, primary osd.7:

- e771, num_zones 2 -> 1: partial writes 770'1617 and 770'1618, which skip shards 1 and 4, are in flight.
- e772: proc_master_log() keeps both, and PGBackend::partial_write() advances pwlc for pool.nonprimary_shards,
  which is now shard 1 only: shard 1 reaches 770'1618, shard 4 stays at 767'1616. The PG does not go active.
- e774, num_zones 1 -> 2: shard 4's range ends earliest, so osd.11(4) supplies the authoritative log, head
  767'1616. consider_adjusting_pwlc(767'1616) logs "shard 1 pwlc rolled backward to 767'1616,767'1616", although
  shard 1 (osd.4) is at 766'1607. Keeping 1617 and 1618 makes its range 767'1616..770'1618, and the primary
  sends it with last_update 770'1618.
- osd.4 is at 766'1607, below 767'1616, and asserts.

The shard missed no write that touched it; only the range is wrong.

consider_adjusting_pwlc() sets a range that ends past the head to (head, head), so it also moves the start
past a shard still below the head. consider_rollback_pwlc() keeps the start in the same case. While num_zones
does not change, every nonprimary shard's range moves together, so the head never falls inside another shard's
range; the num_zones change is what separates them.

It needs partial writes in flight when num_zones drops, and num_zones raised again before the PG goes active at
the lower count. The num-zones-flip thrasher (https://github.com/ceph/ceph/pull/74061) raised it 2.6 s after lowering
it, while PG 3.e was still in WaitUpThru; main's QA only changes num_zones with no I/O in flight and waits for
active+clean in between.

Fix: roll back only the end of the range, and move the start only when the head is below it. Unit test
PeeringStateTest.PartialWriteNumZonesFlip (2+1 over two zones, num_zones 2 -> 1 -> 2) fails with the assert above
on main (a62dfc246c3) and passes with the fix.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

<pre>
Found by fault-injection testing of https://github.com/ceph/ceph/pull/69112 (pool migration, not yet
merged), with https://github.com/ceph/ceph/pull/72643 also applied.

An EC pool was migrated to a copy of itself three times (a chain of three source pools and the target)
while clients created and removed pool snapshots and OSDs, zones and placement were disrupted. 90 s
after the third migration started, two OSDs aborted in the snap trimmer, one in a PG of the target and
one in a PG of the newest source:
  include/interval_set.h: 568: FAILED ceph_assert(false)
  interval_set<snapid_t>::insert(snapid_t)
  PeeringState::adjust_purged_snaps()
  PrimaryLogPG::AwaitAsyncWork::react(DoSnapWork const&)
The snap being finished was already in purged_snaps. Just before, on_active_advmap had queued new
removed_snaps for trimming. Seen once; not reproduced; cause not analysed.
</pre>

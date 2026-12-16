Reporting here the issue from https://www.spinics.net/lists/ceph-users/msg71893.html as a request to improve the situation:

When a rebalance is running, *ceph osd safe-to-destroy* and *ceph osd purge* error out with

    Error EAGAIN: OSD(s) 76 have no reported stats, and not all PGs are active+clean; we cannot draw any conclusions.

even when there's no data on the OSD to remove.

The consensus in that thread seems to be that it *should* be safe to remove the OSD in this case.

When the cluster is being changed, and on HDD clusters with many disks (with associated frequent hardware failures) there's almost always some rebalance going on, so it is very annoying/limiting to not be able to safely remove unused OSDs. It is equally not good to just _--force_ when it shouldn't be necessary.

If this is hard to implement, as an intermediate step could the docs perhaps be adjusted to explain exactly the when this situation is safe?

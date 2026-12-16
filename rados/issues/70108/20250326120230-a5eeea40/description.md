use of DeleteRange was effectively disabled in 2020 with https://github.com/ceph/ceph/pull/33439:
> Existing results show cpu and latency issues when DeleteRange is invoked for all objects

since then, https://github.com/ceph/ceph/pull/45904 merged:
> Limits RocksDB omap Seek operations to the relevant key range of the object's omap. This prevents RocksDB from unnecessarily iterating over delete range tombstones in irrelevant omap CF shards. Avoids extreme performance degradation commonly caused by tombstones generated from RGW bucket resharding cleanup

to me, this sounds like enough motivation to revisit the change from https://github.com/ceph/ceph/pull/33439. how can we validate whether those cpu/latency issues are resolved?

rgw still relies on rocksdb for efficient bulk deletion of omap keys, both for replication log trimming (@cls_rgw_bilog_trim()@ and @cls_log_trim()@) and for the deletion of rados objects that contain omap keys. performance issues around those object deletes recently resurfaced in rgw bug https://tracker.ceph.com/issues/69910

According to Bug #67453: mon: config history causes MON_DISK_BIG - RADOS - Ceph, the monitor needs to clear millions of config-history prefixes.

However, the monitor doesn't support the osd's delete range feature, which is necessary to prevent rocksdb's tombstone accumulation and speed up to delete the osd_memory_target's config-history.

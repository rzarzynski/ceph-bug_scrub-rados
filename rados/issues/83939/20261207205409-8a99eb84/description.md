With the default @bluestore_rocksdb_cfs@
(@O(3,0-13)=block_cache={type=binned_lru}@),
@RocksDBStore::apply_block_cache_options()@ gives the onode column family its
own BinnedLRU block cache of @rocksdb_cache_size@, 512 MiB by default.

When @bluestore_cache_autotune@ is enabled, @BlueStore::MempoolThread@ adds that
cache to the PriorityCache manager as @kv_onode@ and sizes it within
@osd_memory_target@. When autotuning is disabled, nothing resizes it: at mount
@BlueStore::_prepare_db_environment()@ calls
@db->set_cache_size(cache_kv_ratio * cache_size)@, which sizes only the default
block cache, and MempoolThread has no PriorityCache manager. The onode cache
stays at @rocksdb_cache_size@, outside the @bluestore_cache_size*@ budget, while
the @bluestore_cache_kv_onode_ratio@ share of the cache size is computed in
@_resize_shards()@ but not applied.

Expected: without autotuning, size the onode column family's cache to
@bluestore_cache_kv_onode_ratio * cache_size@, as the default block cache is
sized to @bluestore_cache_kv_ratio * cache_size@.

Found in review of https://github.com/ceph/ceph/pull/74462 . That PR's
BLUESTORE_CACHE_EXCEEDS_MEMORY_TARGET check counts the onode cache in the
meantime.

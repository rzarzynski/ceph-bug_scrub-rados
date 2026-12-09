<pre>
Found testing https://github.com/ceph/ceph/pull/69112 (pool migration, not yet merged).

After copying the object at the watermark, the source primary's pool_migration_source_delete() could
not get the object's write lock ("pool migration delayed on ...; could not get lock, will retry").
The retry runs only from recover_pool_migration(), which needs a recovery slot, but the migration op
that copied the object holds that slot until the delete completes. With osd_recovery_max_active=1 the
PG's migration never finishes: "_recover_now active 1 + reserved 0 >= max 1" every second.

The lock was held once by a client read and once by the target's own COPY_GET of the object. Seen
twice in cluster runs (EC k=2 m=1 source); not reproduced on demand.
</pre>

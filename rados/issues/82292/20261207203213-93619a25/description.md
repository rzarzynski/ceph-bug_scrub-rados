<pre>
Found by fault-injection testing of https://github.com/ceph/ceph/pull/69112 (pool migration, not yet
merged).

A client that opens the pool by name after a migration started gets the migration target's pool id.
Its copy_from reaches the right PG (librados routes an op on the target back to the source while the
PG has not migrated), but the OSD reads the copy source with its own Objecter at the oloc it was
given, the target's id. The OSD's Objecter never sets honor_pool_migration (only librados, Client and
the MDS do), so the read goes straight to the target PG, where the object is not yet, and the copy
fails with -ENOENT. A plain read of the same object from the same client works.

Reproduce (1 mon, 3 OSDs): create a pool and put src; 'rados cp src before' works; set norecover and
nobackfill so that no PG finishes migrating; 'ceph osd pool migrate'; 'rados get src' works and
'rados cp src after' fails with "(2) No such file or directory".

The OSD's own migration copies must keep going to the target directly, so a fix is per op.
</pre>

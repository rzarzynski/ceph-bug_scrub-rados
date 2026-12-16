<pre>
A stray clone is a clone that is still in the store although the snaps it belongs to have
been purged: they have left removed_snaps_queue and are in the OSD's purged_snaps rows. The
purged_snaps scrub (OSD::scrub_purged_snaps(), SnapMapper::Scrubber::run()) finds such clones
and calls PG::queue_snap_retrim() so the PG trims them again. Pool migration loses them:

1. A migration source PG that has not migrated yet does not trim
   (NotTrimming, src/osd/PrimaryLogPG.cc:18338):

     (pg->pool.info.is_migration_src() &&
      !pg->pool.info.has_pg_migrated(pg->info.pgid.pgid))

   so the retrim the scrub queues waits until the PG has migrated.

2. When the PG migrates, the copy drops a clone's snaps only if they are still in the source
   pool's removed_snaps_queue (process_copy_chunk(), PrimaryLogPG.cc:10379, and the snapset
   filter in finish_copyfrom(), PrimaryLogPG.cc:10904). A stray's snaps have already left the
   queue, so the clone is copied to the target with them, and the target's SnapMapper gets
   mappings for them. The source object is then deleted, so the queued retrim on the source
   PG finds nothing.

3. The target pool has no purged_snaps rows for those snaps. The monitor adds a removal to the
   target only for snaps removed after the migration started
   (OSDMonitor::insert_new_removed_snap(), src/mon/OSDMonitor.cc:4629), and never copies the
   source's earlier purged intervals. The target's snap_trimq comes from its own removed snaps.
   So neither the snap trimmer nor the purged_snaps scrub on the target ever looks at these
   snaps, and the clone stays in the target pool for good. A chain of migrations has the same
   gap at each step.

Effect: a silent space leak, only for objects that already had a stray clone when the
migration reached their PG. It matters more now that 43ce7a9acc0 (PR 72544) makes the
purged_snaps scrub find strays it used to miss: the retrim it queues works for pools that are
not migrating and for target pools, but not for a source PG that has not migrated yet.

Found by reading the code while reviewing PR 74289 (the umbrella backport of PR 72544); not
reproduced. Line numbers are at main 27dbfbb50df. Neither PR 72783 (pool migration fix pack 1)
nor PR 74952 (fix pack 2, head f8d9389bf2d) changes the trimmer gate or these copy filters.

Possible fixes:
* Make the migration copy also drop clone snaps that the source pool has already purged (the
  OSD has them in its purged_snaps object, see SnapMapper::_lookup_purged_snap()), and drop a
  clone left with no snaps, as the removed_snaps_queue case already does.
* Or have the purged_snaps scrub check a target pool's mappings against the purged rows of
  its migration chain's root pool, since snap ids are allocated only at the root.
</pre>

<pre>
Teuthology job 801313 failed in a pool migration run of fix pack 1 (build e9158df6aec,
ceph-ci wip-jamiepryde-pool-migration-fix-pack-1-271126). It failed with "wait_for_recovery:
failed before timeout expired".

Run: https://pulpito.ceph.com/jamiepryde-2026-11-27_14:16:39-rados-wip-jamiepryde-pool-migration-fix-pack-1-271126-distro-default-trial/801313/

Description: rados/thrash/{... thrashers/pggrow workloads/set-chunks-read pool-migration$/{none-3} ...}

The migration source PG deadlocks with the target PG on a chunked manifest object. Each
stuck object holds a recovery op on the source primary. Once the source PG holds all of the
OSD's recovery slots, the other PGs on that OSD can't recover.

What happens

Source pool 4 (unique_pool_0) is migrating to pool 5. Source PG 4.c is primary on osd.15.
Target PG 5.c is primary on osd.10.

1. recover_pool_migration() on 4.c starts the migration of
   4:31b428e9:::trial16617948-9:head, which is dirty|manifest (chunked). It takes a recovery
   op (rops=1) and sends copy-from to 5.c.
2. 5.c sends a copy-get (flags read+map_snap_clone, not rwordered) back to 4.c.
3. The copy-get isn't write-ordered, so it passes the degraded check in do_op. It then
   reaches maybe_handle_manifest_detail(). In the TYPE_CHUNKED case, the copy-get may read
   data and can_proxy_chunked_read() returns false for it, so it reaches the
   is_degraded_or_backfilling_object(head) check. That check returns true because the object
   is in the range being migrated (is_pool_migration_in_progress(), PrimaryLogPG.cc:709 at
   e9158df6aec). The op is parked with wait_for_degraded_object() (PrimaryLogPG.cc:3115).
4. The object stops counting as in progress only when its migration finishes, and the
   migration needs this copy-get to finish first. Neither side makes progress.

From osd.15:

  15:52:57.000 ... active+migrating ... recover_pool_migration current_target_pg: 5.c
  15:52:57.000 ... start_recovery_op 4:31b428e9:::trial16617948-9:head (0/10 rops)
  15:52:57.000 ... pool migration copying 4:31b428e9:::trial16617948-9:head
  15:52:57.000 ... do_op: op osd_op(osd.10.49:40 4.c 4:31b428e9:::trial16617948-9:head [assert-version v3,copy-get max 8388608 in=29b] ... ondisk+read+map_snap_clone+known_i...
  15:52:57.000 ... maybe_handle_manifest_detail: 4:31b428e9:::trial16617948-9:head is degraded, waiting

The same thing then happens to each manifest object that 4.c starts to migrate. osd.15 logs
"is degraded, waiting" 30 times on 4.c. By 15:56:13, 4.c holds 10 of osd.15's 10 recovery
ops (rops=10), and it still holds them at 16:19:32. The object above never logs "finished
migrating".

PG 4.e on osd.15 has been active+recovering with m=17 since 15:58:37, and it never starts a
recovery op. At 16:19:24 wait_for_recovery times out on 4.e, and the thrasher fails the job.

Jobs 801348 (workloads/dedup-io-mixed) and 801351 (workloads/dedup-io-snaps) from the same
run showed the same slow copy-get/copy-from ops. Both were killed, and I haven't analysed
them in detail.

Notes on a fix

* do_op already lets a migration copy-get through when HEAD is being migrated, but only for
  snaps (PrimaryLogPG.cc:2608). There's no equivalent for a head object that has a manifest.
* Skipping the degraded wait for a migration copy-get may not be enough. If the check is
  skipped, the chunked path promotes any missing chunks (promote_object(),
  PrimaryLogPG.cc:3135), which writes to an object that is in the middle of being migrated.
  Also, do_copy_get() doesn't send the manifest (object_copy_data_t has no chunk_map), so it
  looks like the target would receive the object without its manifest or chunk refcounts. I
  haven't checked how migration is meant to handle manifest objects. Neither the design doc
  (doc/dev/pool-migration-design.rst) nor pools.rst mentions them.
* This is related to #83651: is_degraded_or_backfilling_object() blocks ops for migration
  reasons, and a migration op waits on that block.

Logs are in the run archive (remote/*/log/ceph-osd.15.log.gz for the source side,
ceph-osd.10.log.gz for the target).
</pre>

Raised by Claude Code (https://claude.com/claude-code).

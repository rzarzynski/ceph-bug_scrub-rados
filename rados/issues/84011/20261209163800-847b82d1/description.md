<pre>
Objecter decides whether to hold a write for a full pool, and whether to resend writes when a
pool stops being full, from the full flag of the op's base pool only (base_oloc.pool):

  target_should_be_paused(), src/osdc/Objecter.cc:3117
    const pg_pool_t *pi = osdmap->get_pg_pool(t->base_oloc.pool);
    ...
    bool pausefull = t->respects_full() &&
      (_osdmap_full_flag() || _osdmap_pool_full(*pi));

  _scan_requests(), Objecter.cc:1268 (and 1229 for linger ops)
    force_resend_writes = force_resend_writes ||
      (*pool_full_map)[op->target.base_oloc.pool];

With pool migration, _calc_target() sends many ops to another pool: an object below the
watermark, or in a migrated PG, goes to the migration target, and an op whose base pool is a
migration target goes back to the root (Objecter.cc:3330-3420). The OSD enforces the full flag
of the pool its PG is in:

* prepare_transaction() drops a write that adds data to a full pool, without a reply
  ("full, dropping request (bad client)", PrimaryLogPG.cc:9683; execute_ctx() at 4769).
* do_op() discards a write sent with a map older than the one that marked the PG's pool full
  (PrimaryLogPG.cc:2352; last_epoch_marked_full is set in PeeringState.cc:683).

The monitor marks each pool full on its own, by quota or by having PGs on full OSDs
(OSDMonitor.cc:1715), and nothing ties the flags of a migration's source and target together.

So when the pool an op is routed to is full and its base pool is not, Objecter sends the
write, the OSD drops it, and when the full flag clears _scan_requests() doesn't resend it,
because the base pool's flag never changed. The write hangs until something else resends it:
an interval change of its PG, an OSD session reset, or rados_osd_op_timeout (off by default).

Cases:

* After a migration completes. Clients keep pool A's id ("End of Migration" in
  doc/dev/pool-migration-design.rst), and A is a stub with no PGs, so it is never marked full.
  All their writes go to B, so while B is full (quota or full OSDs) the writes are dropped,
  and they aren't resent when B stops being full. This lasts as long as clients use A's id,
  e.g. CephFS file layouts and RBD clone parent references.
* During a migration, with the source as the base pool: writes to migrated objects go to the
  target. If the target is full and the source isn't, they hang.
* During a migration, with the target as the base pool (a client that looked the pool up after
  the migration started): writes to unmigrated objects go to the root. If the root is full,
  they hang until their PG finishes migrating and the next map moves them to the target.

Cache tiers (write_tier) have always had the same base-pool-only check, so the code isn't
new, but pool migration makes a routed pool other than the base pool the normal case.

Suggested fix:
* target_should_be_paused(): pause on the full flag of either base_oloc.pool or
  target_oloc.pool (_calc_target() has set target_oloc when it calls it, Objecter.cc:3508).
* _scan_requests(): force a resend of writes when pool_full_map is set for either the base
  pool or the pool the op was last sent to (op->target.target_oloc.pool, read before
  _calc_target() overwrites it), as that is the pool that may have dropped it.
* A librados test: migrate pool A to B, set a quota on B below its usage so it is marked full,
  write through an IoCtx on A's id, clear the quota, and check that the write completes.

The kernel client has the same fix in "libceph: hold a write while the pool it is sent to is
full" (commit 9105551844d2 in https://github.com/aainscow/ceph-client/pull/3).

Also to check: Client::_handle_full_flag() (src/client/Client.cc:3360) cancels writes with
op_cancel_writes(-ENOSPC, pool), which matches target_oloc.pool (Objecter.cc:3057), but then
purges ObjectCacher sets only for inodes with layout.pool_id == pool. For a migrated data pool
the inodes still have the source's id, so their dirty data may not be purged and the cancelled
writes may be reissued. Not traced through.

Found by code inspection, not reproduced.

Build 05bb79265fb = main 40e758bb5bf + pool migration fix pack 1 (line numbers are at that
build). main has the same code.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

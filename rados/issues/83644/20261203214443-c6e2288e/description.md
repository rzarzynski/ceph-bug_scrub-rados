<pre>
osd pool migrate refuses to start while the source pool's pg_num is changing (pg_num !=
pg_num_target, or pg_num_pending != pg_num), but it does not check pgp_num. After a pg_num
increase the mgr raises pg_num first and then steps pgp_num up towards pgp_num_target, so there
is a window where pg_num has reached its target and pgp_num has not. A migration started in that
window passes the check, and then pins both pools' counts:

    for (pg_pool_t *mp : {spi, pi}) {
      mp->set_pg_num_target(mp->get_pg_num());
      mp->set_pgp_num_target(mp->get_pgp_num());
      mp->set_pg_num_pending(mp->get_pg_num());
    }

The source's pgp_num_target drops to its current, smaller pgp_num. The source also gets
nopgchange, and the mon refuses pg_num and pgp_num changes to a pool with migration_src or
migration_target set. The source keeps migration_target after the migration completes, so
nothing can raise its pgp_num again: the pool reports SMALLER_PGP_NUM (HEALTH_WARN) for as long
as it exists, and osd pool set <pool> pgp_num is refused.

Seen in fault-injection testing of a vstart cluster (replicated size 3, 8 OSDs), on
https://github.com/ceph/ceph/pull/72783. That PR does not change this code (the check and the
pinning are in main), so the same can happen on main. 3 of 29 migrations in one 4-hour run were
affected. For the first one:

  04:32:16  pg_num of pool chaos (id 2) set from 32 to 64
  04:32:29  osd pool migrate chaos: pool 2 renamed to .migrate-1, migrating to a new pool chaos
  after the migration completed, pool 2 (.migrate-1):
            pg_num 64, pg_num_target 64, pgp_num 32, pgp_num_target 32,
            flags hashpspool,nopgchange,..., migration_target 32, migrating_pgs []

  [WRN] SMALLER_PGP_NUM: 3 pools have pg_num > pgp_num
      pool .migrate-11 pg_num 64 > pgp_num 59
      pool .migrate-1 pg_num 64 > pgp_num 32
      pool .migrate-21 pg_num 32 > pgp_num 24

Suggested fix: also return EBUSY while pgp_num != pgp_num_target, like the pg_num check.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

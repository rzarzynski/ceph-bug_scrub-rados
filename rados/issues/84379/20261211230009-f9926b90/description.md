<pre>
When a pool migration finishes, the source pool is kept as a .migrate-N stub so
that clients still holding its pool id are redirected to the new pool. The stub
keeps every PG it had. They are empty and nothing uses them for I/O once the
migration has finished, but they still peer, appear in 'ceph pg ls', count
towards mon_max_pg_per_osd, and use OSD resources. Every finished migration
leaves another set, and the stub cannot be deleted on its own (by design: it is
removed with the target pool).

Reproduced on a vstart cluster (3 mons, 6 OSDs) built from PR 74952 (pool
migration fix pack 2, head f8d9389bf2d, which also contains the PR 72783
commits). The code paths below are the same on main.

    ceph osd pool create pm_stub 8
    ceph osd pool application enable pm_stub rados
    (20 objects written)
    ceph osd pool migrate pm_stub 8 replicated --size 2 --yes-i-really-mean-it
    -> pool 2 is now '.migrate-1', pool 3 is 'pm_stub'
    (migration finished after 17 s)

    $ ceph df
    .migrate-1   2    8      0 B        0      0 B      0    198 GiB
    pm_stub      3    8    151 B       20  160 KiB      0    297 GiB

    $ ceph pg ls-by-pool .migrate-1
    8 PGs, 0 objects in total

    $ ceph osd pool rm .migrate-1 .migrate-1 --yes-i-really-really-mean-it
    Error EPERM: Pool '.migrate-1' is a pool migration source pool for pool
    'pm_stub'. Delete that pool to remove the whole migration chain

'rados -p .migrate-1 ls' still lists the 20 objects, but only because the client
redirects the listing to the target (the client log shows 9 of the 10
list_nobjects calls going to pool 3), so no data is left behind in the stub.

The design doc (doc/dev/pool-migration-design.rst, "End of Migration") intended
the old pool to have no PGs: "We will want to ensure that the old pool has no PGs
associated with it, we can do this by reducing the number of PGs it has to 0 and
letting the same code that runs when PGs are merged clean up and delete the old
PGs." This was not implemented, and nothing can reduce the stub's PG count today:

  - pg_pool_t::is_migrating() is true for as long as migration_target is set,
    which for a stub is forever, so OSDMonitor::prepare_command_pool_set()
    refuses pg_num/pgp_num changes on the stub ("change is disabled while the
    pool is migrating"), and the migration pins pg_num_target to pg_num.
  - The migration sets nopgchange on the source pool.

0 PGs is not reachable with the existing machinery: the monitor refuses
pg_num < 1, a merge folds PG N into its parent and PG 0 has none, and much of the
code assumes pg_num >= 1. Shrinking the stub to 1 PG after the migration has
finished would use the existing PG merge path and free almost all of the
footprint (32 -> 1 PG per stub for a 32 PG pool).

Things a fix needs to handle:

  - Telling a finished stub apart from an active migration source. A stub's
    migration_target points at the newest pool, which may itself be migrating
    from a different source, so the check should be "this pool is not the
    newest pool's migration_src", not "the newest pool is not migrating".
  - The stub's nopgchange flag.
  - Timing: in PR 72783, Objecter::_calc_target() routes force-resent ops for a
    finished migration to the source PG ('migrated = !force_resend') so it can
    answer them from its pg_log dups. pg_log_t::merge_from() keeps dups but drops
    log entries, so the merge should only start once that resend window has
    passed (some epochs after the migration finishes).
  - doc/rados/operations/pools.rst (PR 72783) says the stub is kept "with its
    placement group count fixed", which would need updating.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

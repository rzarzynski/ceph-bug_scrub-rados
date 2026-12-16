<pre>
When a pool whose objects have omap is migrated to an erasure coded pool that
does not support omap (no ec_optimizations, so no supports_omap flag), the
migration is accepted but never finishes. The first omap object it copies fails
with EOPNOTSUPP, the source PG treats that as fatal and goes to migration_error,
and the migration makes no more progress. Every object stays in the source pool,
so omap reads and writes through the pool name keep working (they are routed to
the source), while 'ceph osd pool ls detail' shows a target pool without
supports_omap.

Reproduced on a vstart cluster (3 mons, 6 OSDs) built from PR 74952 (pool
migration fix pack 2, head f8d9389bf2d, which also contains the PR 72783
commits). The code paths below are the same on main.

    ceph osd erasure-code-profile set pm_jer_k2m2 plugin=jerasure technique=reed_sol_van \
        k=2 m=2 crush-failure-domain=osd
    ceph config set mon osd_pool_default_flag_ec_optimizations false
    ceph osd pool create pm_leg 8
    ceph osd pool application enable pm_leg rados
    for i in 0 1 2 3 4 5 6 7 8 9; do
        echo "leg-$i" | rados -p pm_leg put seed$i -
        rados -p pm_leg setomapval seed$i ok ov$i
    done
    ceph osd pool migrate pm_leg 8 erasure pm_jer_k2m2 --yes-i-really-mean-it
    -> pool 2 is now '.migrate-1', pool 3 is 'pm_leg'

300 s later the migration has not moved any object:

    $ ceph health detail
    [WRN] POOL_MIGRATION: Pool migration: 0/10 objects migrated (0.000%),
          1 pool migrating, 8 pgs migrating

    $ ceph osd pool ls detail | grep pm_leg
    ... flags hashpspool,ec_overwrites ...

    $ ceph pg ls-by-pool .migrate-1
    one PG in migration_error; 'ceph df' shows .migrate-1 still holds all 10 objects

    $ rados -p pm_leg getomapval seed0 ok          -> ov0
    $ rados -p pm_leg setomapval seed0 newk newv   -> ok
    $ rados -p pm_leg getomapval seed0 newk        -> newv

The client log (--debug-objecter=20) for the setomapval shows it is routed to the
source pool:

    _calc_target target seed0 @2 -> pgid 2.a18c0fc0

The OSD logs show the copy failing on the target and the source PG stopping:

    osd.0 pg[3.6s0 ... active+migrating] process_copy_chunk complete r = (95) Operation not supported
    osd_op_reply(2 seed9 [copy-from ver 2] v0'0 uv0 ondisk = -95 ((95) Operation not supported))
    osd.1 pg 2.6: handle_pool_migration_copy_failure 2:639f2276:::seed9:head failed with -95
    osd.1 pg 2.6: handle_pool_migration_copy_failure unknown error (95) Operation not supported, treating as fatal
    osd.1 pg 2.6: handle_pool_migration_copy_failure copy_from failed with fatal error (95) Operation not supported, entering quiesce mode
    osd.1 pg 2.6: handle_pool_migration_quiesce_complete signaling error (95) Operation not supported

Cause: on the target, PrimaryLogPG::process_copy_chunk() (src/osd/PrimaryLogPG.cc
~10348 on main) turns a copy that carries omap data or an omap header into
-EOPNOTSUPP when the pool does not support omap. The source side
(fill_in_copy_get()) sends the omap because the source pool supports it. On the
source, PrimaryLogPG::handle_pool_migration_copy_failure() (~16382) does not
list EOPNOTSUPP as retryable or fatal, so it falls into the "unknown error,
treating as fatal" case, the PG quiesces and stop_pool_migration_error() puts it
in migration_error. Health only reports POOL_MIGRATION progress, so nothing
says why the migration has stopped.

</pre>

Raised by Claude Code (https://claude.com/claude-code).

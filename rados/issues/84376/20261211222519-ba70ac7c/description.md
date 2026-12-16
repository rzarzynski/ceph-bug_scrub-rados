<pre>
After 'ceph osd pool migrate', 'rados rmsnap' cannot remove a pool snapshot that
'rados lssnap' still lists. It fails with ENOENT, while 'ceph osd pool rmsnap' on
the same snapshot works. This happens both for snapshots taken before the
migration and for snapshots taken with 'rados mksnap' after it.

Reproduced on a vstart cluster (3 mons, 6 OSDs) built from PR 74952 (pool
migration fix pack 2, head f8d9389bf2d, which also contains the PR 72783
commits). The code paths below are the same on main.

    ceph osd pool create pm_snap 8
    ceph osd pool application enable pm_snap rados
    echo x | rados -p pm_snap put o -
    rados -p pm_snap mksnap s1
    ceph osd erasure-code-profile set pm_isa_k2m2 plugin=isa technique=reed_sol_van \
        k=2 m=2 crush-failure-domain=osd
    ceph osd pool migrate pm_snap 8 erasure pm_isa_k2m2 --enable-ec-optimizations \
        --yes-i-really-mean-it
    (wait for the migration to finish)
    -> pool 2 is now '.migrate-1' (migration_target 3),
       pool 3 is 'pm_snap' (migration_root 2)

    $ rados -p pm_snap lssnap
    1   s1   ...
    1 snaps

    $ rados -p pm_snap rmsnap s1
    error removing pool pm_snap snapshot s1: (2) No such file or directory

    $ ceph osd pool rmsnap pm_snap s1
    removed pool pm_snap snap s1

    $ rados -p pm_snap mksnap post
    $ rados -p pm_snap rmsnap post
    error removing pool pm_snap snapshot post: (2) No such file or directory

The client log (--debug-objecter=20) shows the check is made against the target
pool, and no pool op is sent to the monitor:

    client.4393.objecter delete_pool_snap; pool: 3; snap: s1
    error removing pool pm_snap snapshot s1: (2) No such file or directory
    (no pool_op_submit)

The OSDMap has the snapshot on the root (the stub), not on the target:

    ceph osd pool ls detail --show-all -f json
      pool 2 .migrate-1  pool_snaps: ['s1']
      pool 3 pm_snap     pool_snaps: []

Cause: after a migration, pool snapshot metadata (snap_seq, snap ids and the pool
snaps) lives on the migration root. The monitor redirects every snap pool op to
the root (OSDMonitor::preprocess_pool_op() and prepare_pool_op(), "redirecting
snap op"), and the Objecter reads from the root via get_pool_migration_root() in
pool_snap_by_name(), pool_snap_get_info() and pool_snap_list(). That is why
lssnap, mksnap and 'ceph osd pool rmsnap' work. But Objecter::delete_pool_snap()
(src/osdc/Objecter.cc ~4898 on main) checks p->snap_exists(snap_name) on the pool
id it is given. A client that opened the pool by name holds the target's id, the
target has no pool snaps, and the op is completed locally with snapshot_dne
(ENOENT) before it reaches the monitor.

Objecter::create_pool_snap() (~4829) has the same pre-check on the target, so a
duplicate snap name is not caught on the client and is left to the monitor.

Expected: delete_pool_snap() and create_pool_snap() resolve the pool with
get_pool_migration_root() before the snap_exists() check, as the other pool snap
lookups do. librados and neorados both go through these functions.

Workaround: 'ceph osd pool rmsnap POOL SNAP'.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

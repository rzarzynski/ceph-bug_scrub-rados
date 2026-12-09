<pre>
After 'ceph osd pool migrate' of a CephFS data pool, the commands that look up the
file system's pools by the MDSMap pool id find the migration stub instead of the
pool that now holds the data. Test on vstart, with the fix for #83434 (PR 72783)
applied so the target pool keeps the cephfs application. The code paths below are
the same on main:

    ceph fs volume create pmv
    (50 objects written to cephfs.pmv.data)
    ceph osd pool migrate cephfs.pmv.data 32 replicated --size 2
    -> pool 3 is now '.migrate-1' (migration_target 4),
       pool 4 is 'cephfs.pmv.data' (migration_root 3) and holds the data

The MDSMap keeps data_pools [3]. This is correct: every inode's file layout stores
pool 3, and clients redirect that I/O to pool 4. The MDSMap must not be repointed.
But:

1. 'ceph fs ls' (MDSMonitor) names the stub:
       name: pmv, metadata pool: cephfs.pmv.meta, data pools: [.migrate-1 ]

2. 'ceph fs status' (mgr/status) shows the stub's name and stats:
            POOL         TYPE     USED  AVAIL
       cephfs.pmv.meta  metadata   136k   131G
          .migrate-1      data       0    131G
   while 'ceph df' shows the data in pool 4:
       .migrate-1        3   32      0 B        0      0 B      0    132 GiB
       cephfs.pmv.data   4   32   33 MiB       50   66 MiB   0.02    198 GiB

3. 'ceph fs volume info' (mgr/volumes) does the same:
       "data": [{"avail": 141687144448, "name": ".migrate-1", "used": 0}]

4. 'ceph fs volume rename pmv pmv2' renames the stub, not the data pool:
       3 cephfs.pmv2.data  {'cephfs': {'data': 'pmv2'}}  migration_target 4
       4 cephfs.pmv.data   {'cephfs': {'data': 'pmv'}}   migration_root 3
   The pool holding the data keeps the old volume's name and application metadata,
   and the stub, normally hidden as .migrate-N, gets an ordinary name.

5. 'ceph fs volume rm pmv2' removes the file system and the metadata pool, then fails:
       Error EPERM: Pool 'cephfs.pmv2.data' is a pool migration source pool for pool
       'cephfs.pmv.data'. Delete that pool to remove the whole migration chain
   Both data pools are left behind, and running 'fs volume rm' again returns ENOENT
   (the volume is gone). 'ceph osd pool rm cephfs.pmv.data cephfs.pmv.data
   --yes-i-really-really-mean-it' removes the chain.

Not tested, but the same lookup exists in: the dashboard (controllers/cephfs.py, the
pool usage table and the pool list), and prometheus ceph_fs_metadata, which exports
the stub's pool id in its data_pools label.

Cause: each of these takes mdsmap['data_pools'] and looks the id up directly in the
OSDMap (status/module.py ~189, volumes/fs/volume.py volume_info,
volumes/fs/operations/volume.py get_pool_names(), MDSMonitor 'fs ls'). After a
migration that id is the stub.

Expected: resolve a pool id to the current pool before display or pool operations.
A stub has migration_target, and every stub in a migration chain points at the
newest pool, so one hop is enough. While a migration is running, USED should be the
stub's plus the target's (unmigrated objects are still in the stub) and AVAIL the
target's. A shared helper (mgr_util for the mgr modules, an OSDMap helper next to
get_pool_migration_root() for the mon) keeps them consistent. Raw ids in JSON output
(data_pool_ids) and 'fs dump'/'fs get' should stay as the MDSMap's ids. With the
pool resolved, 'fs volume rm' deletes the target and with it the whole chain, and
'fs volume rename' renames the pool holding the data.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

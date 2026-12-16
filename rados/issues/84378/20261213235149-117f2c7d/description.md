<pre>
After 'ceph osd pool migrate' of an RBD image's data pool, or of the pool that
holds a clone's parent, 'rbd info' names the .migrate-N stub instead of the pool
that now holds the data: "data_pool: .migrate-1" for the image and
"parent: .migrate-2/par@s" for the clone. I/O is not affected: reads of the image
and of the clone work after the migrations, because the stub redirects them to
the new pool. This is the RBD counterpart of #84269 (CephFS).

Reproduced on a vstart cluster (3 mons, 6 OSDs) built from PR 74952 (pool
migration fix pack 2, head f8d9389bf2d, which also contains the PR 72783
commits). The code paths below are the same on main.

    ceph osd erasure-code-profile set pm_isa_k2m2 plugin=isa technique=reed_sol_van \
        k=2 m=2 crush-failure-domain=osd
    ceph osd pool create pm_rbd_meta 8
    ceph osd pool create pm_rbd_data 8
    ceph osd pool application enable pm_rbd_meta rbd
    ceph osd pool application enable pm_rbd_data rbd
    rbd create --size 64 --data-pool pm_rbd_data pm_rbd_meta/dpimg
    rbd bench --io-type write --io-size 4K --io-total 4M pm_rbd_meta/dpimg
    rbd snap create pm_rbd_meta/dpimg@s1

    ceph osd pool create pm_rbd_par 8
    ceph osd pool create pm_rbd_child 8
    ceph osd pool application enable pm_rbd_par rbd
    ceph osd pool application enable pm_rbd_child rbd
    rbd create --size 32 pm_rbd_par/par
    rbd bench --io-type write --io-size 4K --io-total 1M pm_rbd_par/par
    rbd snap create pm_rbd_par/par@s
    rbd snap protect pm_rbd_par/par@s
    rbd clone pm_rbd_par/par@s pm_rbd_child/ch

    ceph osd pool migrate pm_rbd_data 8 erasure pm_isa_k2m2 --enable-ec-optimizations \
        --yes-i-really-mean-it
    (wait for the migration to finish)
    -> pool 3 is now '.migrate-1', pool 6 is 'pm_rbd_data'
    ceph osd pool migrate pm_rbd_par 8 erasure pm_isa_k2m2 --enable-ec-optimizations \
        --yes-i-really-mean-it
    (wait for the migration to finish)
    -> pool 4 is now '.migrate-2', pool 7 is 'pm_rbd_par'

    $ rbd info pm_rbd_meta/dpimg | grep data_pool
        data_pool: .migrate-1
    $ rbd info pm_rbd_child/ch | grep parent
        parent: .migrate-2/par@s

    $ rbd bench --io-type read --io-size 4K --io-total 2M pm_rbd_meta/dpimg
    elapsed: 0   ops: 512   ops/sec: 8827.61   bytes/sec: 34 MiB/s
    $ rbd bench --io-type read --io-size 4K --io-total 512K pm_rbd_child/ch
    elapsed: 0   ops: 128   ops/sec: 2723.41   bytes/sec: 11 MiB/s

The image header still stores the original data pool id, which is now the stub's:

    $ rados -p pm_rbd_meta getomapval rbd_header.IMAGE_ID data_pool_id
    00000000  03 00 00 00 00 00 00 00                           |........|

Cause: RBD stores pool ids, not names: the data pool id in the image header and
the parent pool id in the clone's parent spec. After a migration those ids belong
to the stub. This is correct for I/O (the stub has migration_target and clients
redirect to it) and the stored ids must not be rewritten. But the display looks
the id up directly:

  - 'rbd info' data_pool: src/tools/rbd/action/Info.cc (~126-134 on main) opens
    the data pool with ioctx_create2(image.get_data_pool_id()) and prints
    data_io_ctx.get_pool_name().
  - clone parent: librbd::api::Image::get_parent() (src/librbd/api/Image.cc
    ~260 on main) fills pool_name from parent->md_ctx.get_pool_name(), and the
    parent's md_ctx was opened by the stored parent pool id.

Expected: display the pool that now holds the data (the stub's
migration_target; every stub in a chain points at the newest pool, so one hop is
enough), as proposed for CephFS in #84269, while leaving the stored ids and the
I/O path unchanged.

Not tested: other places that turn a stored RBD pool id into a name (for example
'rbd children', 'rbd migration status', rbd-mirror and the dashboard) may show the
stub in the same way.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

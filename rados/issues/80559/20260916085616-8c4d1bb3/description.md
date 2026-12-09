Summary

In PrimaryLogPG::do_osd_ops(), the CEPH_OSD_OP_OMAPGETVALS handler
does not propagate a negative return value from
get_pgbackend()->omap_iterate(). The local variable holding this
return value shadows the outer result variable used by the common
failure path.

Root cause

The OMAPGETVALS handler declares:

    const auto result = get_pgbackend()->omap_iterate(...);

On failure, it jumps to the common failure path without assigning
the error to the outer result variable:

    if (result < 0) {
      goto fail;
    }

However, the fail label is outside this local scope and uses the
outer result:

    fail:
      osd_op.rval = result;

For a standalone OMAPGETVALS request, the outer result remains 0
even when omap_iterate() returns a negative error.

The jump also bypasses encoding the entry count, key/value data,
and truncation flag into osd_op.outdata. Consequently, the operation
can be reported as successful without a valid encoded OMAP response,
instead of returning the backend error.

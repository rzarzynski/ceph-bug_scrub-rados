<pre>
An erasure coded pool's settings live in its erasure code profile. `ceph osd pool ls detail` and `ceph osd dump`
show only the profile's name, k, m and the pool's stripe_width. To learn the plugin or the placement, a user runs
`ceph osd erasure-code-profile get`, and nothing shows the chunk size: the user works it out as stripe_width / k.

Both commands print a pool with the same code, OSDMap::print_pools() for text and pg_pool_t::dump() for JSON, so one
change covers both. For erasure coded pools only, add after ec_coding_shard_count, under the names that
`ceph osd pool create` uses: plugin, technique, stripe_unit (stripe_width / k, so it shows even when nobody set it),
root, zone_failure_domain, osd_failure_domain and class. For example:

    pool 3 'ecpool' erasure profile ecpool-k4-m2 ec_data_shard_count 4 ec_coding_shard_count 2 plugin isa
      technique reed_sol_van stripe_unit 16384 root default osd_failure_domain host size 6 min_size 5 ...

The JSON output gets the same fields. Replicated pools are unchanged. A missing profile, or a key a plugin does
not have, prints nothing for that field.

Tests and docs: a unit test of the text and JSON output for an erasure coded and a replicated pool that fails
before the change; a check of qa/ for scripts that read this text by position; doc/rados/operations/pools.rst,
erasure-code.rst and doc/man/8/ceph.rst.

Not in scope: `ceph osd pool get`, storing stripe_unit in the profile, or what a profile holds.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

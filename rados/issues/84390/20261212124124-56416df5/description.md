<pre>
This depends on PR 71817 (#75062), which must merge first:
https://github.com/ceph/ceph/pull/71817

PR 71817 lets 'ceph fs new' use an erasure-coded metadata pool if the pool
supports omap, with --yes-i-really-really-mean-it, and only with EC data pools
('fs add_data_pool' refuses a replicated data pool for a file system whose
metadata pool is EC). 'ceph osd pool migrate' does not check whether a file
system uses the pool, so it can change a CephFS pool's type without any of these
checks, for example:

    ceph osd pool migrate cephfs.a.meta 8 erasure &lt;profile&gt; --enable-ec-optimizations \
        --yes-i-really-mean-it

Pool migration should allow a CephFS metadata pool to move to a FastEC pool,
under the same rules as fs new:
- the target must have supports_omap (pools with EC optimizations get it
  automatically since umbrella; a target without it stops the migration with
  EOPNOTSUPP, see #84377)
- the same confirmation as fs new (--yes-i-really-really-mean-it)
- the rule that an EC metadata pool needs EC data pools, in both directions:
  refuse migrating a metadata pool to EC while any of the file system's data
  pools is replicated, and refuse migrating a data pool to replicated while the
  metadata pool is EC
- a default data pool moving to EC needs the confirmation that fs new asks for
  (--force)

These checks must find the file system's pools across the migration chain. The
MDSMap keeps the pool ids from before a migration (the .migrate-N stub), while a
pool's name gives the migration target's id (see #84269). PR 71817's own new
checks in fs new and fs add_data_pool read the pool type through the MDSMap ids,
so after a migration they see the stub's old type; they need the same chain-aware
lookup.

Found by reading the code on main (6b78e828dc7), the pool migration fix pack 2
branch (f8d9389bf2d) and PR 71817; not tested.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

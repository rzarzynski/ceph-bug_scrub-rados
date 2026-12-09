<pre>
After 'ceph osd pool migrate data 64' on a replicated pool created with 'ceph osd pool application enable data rados',
the pool that ends up named 'data' has no application:

    pool 3 'data' replicated size 3 min_size 2 crush_rule 1 object_hash rjenkins pg_num 64 pgp_num 64 autoscale_mode on
        last_change 174 flags hashpspool,split_reads,supports_omap stripe_width 0 read_balance_score 2.00
    HEALTH_WARN 1 pool(s) do not have an application enabled
    [WRN] POOL_APP_NOT_ENABLED: application not enabled on pool 'data'

The cluster was HEALTH_OK just before the migration. Seen in both jobs of a cephadm upgrade run on main 0cb54484949 (+ PR 73794,
which does not touch this path), 2026-11-20:
  http://pulpito.front.sepia.ceph.com/aainscow-2026-11-20_14:08:17-upgrade:umbrella-x:pool-migration-wip-aainscow-poolmig-bit54-qa3-261120-distro-default-smithi/775445/
  http://pulpito.front.sepia.ceph.com/aainscow-2026-11-20_14:08:17-upgrade:umbrella-x:pool-migration-wip-aainscow-poolmig-bit54-qa3-261120-distro-default-smithi/775448/

Cause: 'osd pool migrate' builds the target with prepare_new_pool() from the command's parameters (OSDMonitor.cc, the
is_migrate branch of prepare_command_pool_create), which starts from a fresh pg_pool_t; the source's application_metadata
is never copied, and the same is probably true of other per-pool state that is not a creation parameter (pool options
such as compression settings, quotas, snapshot metadata should be checked). When the target takes over the source's name,
clients see a pool with no application, and the health warning appears on every migrated pool.

Expected: the target inherits the source's application metadata (and whatever other metadata a migration is meant to
preserve); a migration with no layout change should leave 'osd pool ls detail' identical apart from the pool id.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

<pre>
Pool migration (https://github.com/ceph/ceph/pull/69112) refuses to start until require_min_compat_client is vampire, and treats a client as able to follow a migration if it sends SERVER_VAMPIRE. A release is the wrong gate: a distribution that backports pool migration to an earlier release has clients that can follow a migration but no release to name, and a release marker claims a whole release of a client that may have only this feature of it. Luminous to Nautilus clients also pass a check on bit 54 alone, because they still send bits 52 and 54 with bit 57.

Wanted:

1. Pool migration and pools over zones (https://github.com/ceph/ceph/pull/72643) share connection feature bit 54, incarnation 2; a peer can follow a migration only if it sends that and SERVER_OCTOPUS.
2. ceph osd set-require-min-compat-client takes the feature's name, pool_migration, as well as a release, after the same check of connected clients, MDSs and mgrs, and ceph osd unset-require-min-compat-client clears it, except while a pool is being migrated. The requirement is a flag of the OSDMap (require_pool_migration), so it changes no encoding and can be backported.
3. ceph osd pool migrate is refused until the flag is set, and while any connected client, MDS or mgr cannot follow a migration.
4. While a migration runs, the mons and OSDs refuse clients that cannot follow it, and the OSDs fail their ops to either pool with EIO; health checks list such clients.

Draft PR: stacked on #69112 and #72643.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

<pre>
Follow-up to https://github.com/ceph/ceph/pull/72643 (pools over zones). One pull request, stacked on #72643 and on
pool migration (https://github.com/ceph/ceph/pull/69112), for four changes:

1. Require one feature of every client. `ceph osd set-require-min-compat-client` accepts a feature name as well as
   a release. The OSDMap carries the requirement and OSDMap::get_features() folds it in, so the monitor and OSD
   checks that enforce release-derived features today enforce it too. A name whose bit needs a release marker is a
   set: bit 54 counts only with SERVER_OCTOPUS, because Luminous to Nautilus clients send it with another meaning.
   As today, the command first checks the connected clients. Design: "Phasing" in
   https://github.com/ceph/ceph/pull/73604.

2. Pool migration and clients that cannot follow it. While a pool is a migration target, a client without the
   feature is refused: `ceph osd pool migrate` returns EPERM while such a client is connected, a migration already
   started is never refused, the OSD returns EIO to such a client on the source and target pools, a health error
   (POOL_MIGRATING_WITH_INCOMPATIBLE_CLIENTS) is raised if one connects during a migration, and a warning
   (POOL_MIGRATION_INCOMPATIBLE_CLIENTS) while one is connected and the experimental feature is enabled.

3. The upgrade commit after a backport. The OSDMap flag CEPH_OSDMAP_STRETCH_ZONES exists so that a release that
   gains pools over zones by a backport can commit the upgrade, but the commit only runs when require_osd_release
   rises. Going from a release without the feature to the same release with it, `ceph osd require-osd-release`
   does nothing (review comment https://github.com/ceph/ceph/pull/72643#discussion_r4511209304). Run the commit
   where require_osd_release is set, and let setting the same release run it while the flag is not set.

4. Older clients reading erasure coded pools over zones (a bug in #72643). An Umbrella client can hang reading an
   erasure coded pool over zones once one OSD fails (k >= 3). For a PG with a pg_temp whose primary is not shard 0,
   the client's pgtemp_undo_primaryfirst assumes the non-primary shards are 1 to k-1, but over zones they repeat in
   each zone ({1,2,5,6} for k=3 m=1), so it gets the primary's shard wrong. Its split read sends the reference
   sub-read to the wrong shard, the OSD's correction for older clients rewrites it to a shard that OSD does not
   hold, and the read is dropped. Recreated twice on standalone: k=3 m=1 with shard 0's OSD down, and with a
   primary-temp. Fix: withhold the split-reads flag of pools over zones from clients without OSD_STRETCH_ZONES
   when the map is encoded for them. By code reading, the same correction also rewrites an older client's
   direct-read shard; check it in the same test.

Each change gets a test that fails without it: unit tests for 1, 3 and the map encoding of 4, the standalone test
of 2, and a standalone recreate of 4 with a released Umbrella client.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

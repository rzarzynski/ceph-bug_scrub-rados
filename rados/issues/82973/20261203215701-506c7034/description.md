<pre>
Follow-up to https://github.com/ceph/ceph/pull/72643 (pools over zones). The monitors cancel a pg_upmap or
pg_upmap_items entry that splits an erasure coded pool's zone block across zones (check_pg_upmaps(),
keeps_zone_blocks()), but they keep one that leaves a PG of a replicated pool over zones in fewer zones than its
peering_crush_bucket_count. Such a PG cannot peer across zones: it stays clean+peered, not active, until the upmap is
removed.

Recreated on a standalone cluster with a replicated pool created with --num_zones 2 --replica 2 and a
`ceph osd pg-upmap` that maps all of a PG's OSDs into one zone. Also seen in teuthology in global stretch mode,
where the OSD thrasher's random pg-upmap did the same:
https://pulpito.ceph.com/aainscow-2026-11-09_17:49:34-rados:thrash-erasure-code-stretch-wip-aainscow-stretch-qa-261109d-distro-default-smithi/736936/
On main, global stretch mode accepts such an upmap with the same result.

Fix: in check_pg_upmaps(), cancel an upmap of a replicated pool over zones that does not leave replica OSDs in each of
num_zones zones, as is done for erasure coded pools, with a unit test that fails before the change.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

<pre>
In https://github.com/ceph/ceph/pull/72643 (pools over zones), calc_ec_acting_stretch() serves each zone block of an
erasure-coded pool from one CRUSH zone. It compares the possible assignments of zones to blocks first by whether
their shards can recover the PG, then by how many positions up[i] or acting[i] fill. Nothing in that comparison
checks the per-zone min_size. So when up leaves a zone below min_size, an assignment that follows up beats one
that fills every position from complete copies in the other zones, and the PG stays undersized+peered although
it could go active.

Seen in two jobs of the OSD-thrasher facet added by fix pack 1 (https://github.com/ceph/ceph/pull/73724), EC k=6
m=2 over two zones, per-zone min_size 7, two OSDs of one zone out but up:
https://pulpito.ceph.com/aainscow-2026-11-10_17:23:09-rados:thrash-erasure-code-stretch-wip-aainscow-stretch-fixpack1-261110d-distro-default-smithi/741799/
https://pulpito.ceph.com/aainscow-2026-11-10_17:23:09-rados:thrash-erasure-code-stretch-wip-aainscow-stretch-fixpack1-261110d-distro-default-smithi/741812/
In 741799, PG 3.51's up set had two holes in the block of zone 1 (6 of 8 positions), and every other position's
shard was held, current, by OSDs of the other zone, as before a split. The PG kept up's assignment, 14 positions
and zone 1 below min_size, until the job timed out, while serving each block from the other zone would have filled
all 16. In 741812 a killed OSD left every assignment short; the choice moved to up's, and when the OSD returned it
never moved back to the one that could go active.

Fix: when comparing assignments, right after recoverability and before the up and acting fit, prefer one whose
current shards (at the authoritative last_update) make the acting set writeable. Shards that are behind do not
count, so acting stays with the only up-to-date copies when a zone returns. The tests' pools get the per-zone
min_size of their zones, so the tests reach writeable layouts.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

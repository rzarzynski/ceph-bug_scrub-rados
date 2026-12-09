I am writing on behalf of Upsun. We recently experienced a region-wide outage that exposed what I believe is a monitoring blind spot in the mgr/mon PG health pipeline: any PG that ends up with an empty acting set (@acting=[], acting_primary=-1@) is invisible to every health check. The cluster reports HEALTH_OK while I/O to those PGs hangs silently and indefinitely.

h2. How we ended up there

A CRUSH map misconfiguration (OSDs added directly to the root instead of into the appropriate intermediate buckets) resulted in a significant number of PGs with empty CRUSH mappings (no acting OSD at all). A significant amount of RBD activity blocked, but @ceph health@ still reported @HEALTH_OK@. No PGs were reported as stale or inactive. As soon as we fixed the CRUSH map, everything instantly recovered.

h2. The bug

Our understanding is that the mgr relies on two mechanisms to detect unhealthy PGs:

# *OSD-reported stats*: An OSD that is primary for a PG reports its state (peering, down, incomplete, etc.). But when no OSD is primary, no OSD reports anything. The old stats persist in the PGMap.
# "check_down_pgs()":https://github.com/ceph/ceph/blob/e2acaa5c8579e1ced4d71c7b14e0cd0d59a44fcf/src/mon/PGMap.cc#L3905-L3907: Marks a PG stale when @acting_primary != -1 && osdmap.is_down(acting_primary)@. This catches the case where a known primary goes down. But when the PG's acting_primary is -1 (no primary at all), the condition fails. And the old cached stats still reference the previous primary, which is still up — just no longer mapped to this PG.

The result is a gap: PGs whose CRUSH mapping returns an empty acting set are never flagged by any code path. The stale cached stats (showing active+clean from before the mapping changed) persist indefinitely. No OSD reports for them ("publish_stats_to_osd()":https://github.com/ceph/ceph/blob/e2acaa5c8579e1ced4d71c7b14e0cd0d59a44fcf/src/osd/PG.cc#L798-L799 gates on @is_primary()@; "collect_pg_stats()":https://github.com/ceph/ceph/blob/e2acaa5c8579e1ced4d71c7b14e0cd0d59a44fcf/src/osd/OSD.cc#L7917-L7919 skips non-primary PGs). The "\"delayed and inverted\" ACTIVE check":https://github.com/ceph/ceph/blob/e2acaa5c8579e1ced4d71c7b14e0cd0d59a44fcf/src/mon/PGMap.cc#L2513 sees the stale stats and raises no warning.

This affects any scenario where a PG ends up with no acting OSD. The specific trigger we hit was a CRUSH misconfiguration, but the monitoring gap is general.

h2. Reproduction

We reproduced this in a containerized 3-OSD cluster on both Ceph v18 (Reef) and v20 (Tentacle). Full reproduction steps are attached. The outline:

# Start a 3-OSD cluster via docker-compose, create a pool, write test objects, wait for all PGs to be active+clean
# Inject a CRUSH map that places one OSD directly in the root while the rule requires @choose firstn 1 type host@
# Observe: @ceph health detail@ reports HEALTH_OK, @ceph pg dump@ still shows affected PGs as active+clean, but @ceph pg map@ shows @up [] acting []@ for ~28% of PGs, and I/O to objects on those PGs hangs indefinitely
# Fix: move the OSD into a host bucket — all PG mappings instantly restore and I/O unblocks

h2. Suggested fix

When the mgr processes a new OSD map, it could recalculate CRUSH mappings for PGs whose cached stats show a healthy state but whose current mapping returns an empty acting set. These PGs should be marked stale or inactive.

We understand that the trigger was a misconfiguration on our side. That said, the fact that the cluster reports HEALTH_OK while silently dropping I/O seems like a gap worth closing regardless of what caused the empty mapping.

Happy to provide additional details or test patches if that would be useful.

h3. Problem 
 
Changing a pool's CRUSH rule to a different failure domain moves far more data than the new rule requires: CRUSH recomputes placement statelessly, and the monitors cancel or prune the balancer's pg_upmap_items (check_pg_upmaps/verify_upmap) without ever looking at the acting set — where the data could often legally stay.
 
Measured on a production map (1600 OSDs, EC 6+2, 16384 PGs, rack -> row):

*84.5%* of the shards move (~24 PiB) while the minimum required by the new failure domain is *26.5%*; 78.6% of the existing upmap entries are wiped.
 
The wipe is also irreversible: under norebalance, changing the rule and immediately reverting it still leaves *12.15%* of the shards (~3.45 PiB) misplaced with zero bytes actually moved. And no existing tooling covers this scenario — CERN's upmap-remapped.py pins PGs back to their acting sets, which after a failure-domain change violate the new rule, so the mons reject its pins.
 
h3. Why pg_upmap_items items are cleared 
 
A pg_upmap_items entry is a list of (from -> to) pairs applied to the raw CRUSH mapping: @to@ (the OSD actually holding the data) substitutes @from@ (an OSD of the raw draw) wherever @from@ appears. When the map changes, OSDMap::check_pg_upmaps re-evaluates each entry  gainst the new raw draw — one draw per PG, by membership, not by position:
 
* whole-entry cancel: if the up resulting from applying the pairs violates the new failure domain (two OSDs sharing a bucket), CrushWrapper::verify_upmap rejects it and the *entire* entry is removed, including its individually valid pairs;

* per-pair prune (only when the above passes): a pair is dropped when its @from@ anchor no longer appears in the new raw draw, or its @to@ is out. Survival therefore depends on the @from@ anchor — an OSD of the *old* draw — never on the @to@ that holds the data, and never on the acting set.

There is no repair path: a violating or orphaned pair is removed, not re-targeted. On the rack -> row change above this gives: 27.5% of entries cancelled by verify_upmap, 51.1% emptied by pruning, and only 13.4% of the pairs surviving, by anchor coincidence. So one cannot even revert to the previous rule immediatly (with norebalance set) without having data rebalancing.
 
h3. Proposal 
 
Opt-in, off by default: with *mon_crush_rule_change_preserve_acting* set, @ceph osd pool set <pool> crush_rule <rule>@ stages pg_upmap_items *in the same map epoch* as the rule change, keeping each shard on an acting OSD whenever the new failure domain allows it and  elocating only the genuine violators (load-aware placement by default, so the pool stays balanced).
 
* Atomic: one epoch, no misplacement window, no norebalance dance; the rule change also becomes safely revertible (round trip = no-op) with no data movement.

* Same map as above: 26.6% moved (the theoretical floor, 3.2x less data), per-OSD spread CoV 3.7%, 1.4% residual balancer work.

* Plain pg_upmap_items, no new encoding; every placement validated with verify_upmap; skipped (plain rule change) when require_min_compat_client < luminous, a pg_num change is in flight, or the pool exceeds *mon_crush_rule_change_preserve_acting_max_pgs* .
 
h3. Live demos

Demo N°1: how much data moves when mon_crush_rule_change_preserve_acting is true/false: https://youtu.be/kkK2IndTKPA
Demo N°2: how the cluster reacts to multiple crush rule changes when mon_crush_rule_change_preserve_acting is true/false: https://youtu.be/-r4BffAzOO4

PR: https://github.com/ceph/ceph/pull/70441
(design details, fill strategies, full measurements, unit test)

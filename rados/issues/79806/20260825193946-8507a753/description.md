Follow-up to the review discussion in https://github.com/ceph/ceph/pull/70622.

The BLUESTORE_LEGACY_MIN_ALLOC_SIZE warning (PR #70622) flags individual OSDs whose BlueStore allocation unit is larger than the one a newly deployed OSD would get. However, as pointed out during review, the real impact boundary of a capability divergence is the pool: when a single pool has PGs on OSDs with different capabilities, space usage and performance cannot be uniform across the pool's PGs, while operators usually expect them to be.

This feature adds a *POOL_MIXED_MIN_ALLOC_SIZE* health warning, raised by the monitor when the BlueStore OSDs a pool spans - the candidate OSDs resolved from the pool's CRUSH rule (CrushWrapper::get_rule_weight_osd_map, same resolution as PGMapDigest::get_rule_avail) -  *report different min_alloc_size values in their OSD metadata* . The typical case is a cluster deployed prior to Pacific where only part of the OSDs have been redeployed with the current 4 KiB default while others still use the 64 KiB legacy allocation unit.

Scoping the comparison to the pool's CRUSH rule means that deliberately mixing devices with different optimal allocation units in one cluster (e.g. coarse-IU QLC vs TLC NVMe) does not raise the warning, as long as they are assigned to distinct device classes / CRUSH rules so that no pool spans both.

The warning summary reports the number of affected pools; the detail lists, for each pool, the min_alloc_size values in use and the number of OSDs using each of them. It can be disabled with the new *mon_warn_on_pool_mixed_min_alloc_size* option (default: true).

min_alloc_size is the first divergence criterion considered. The check is structured so that it can later be extended to other per-pool capability divergences (e.g. compression settings, device capabilities); how the warning message should be adapted per criterion is left to that future work.

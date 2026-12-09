If a stretch pool's CRUSH rule takes a device class (step take dc1 class ssd), the stretch peering checks resolve each OSD to the shadow bucket dc1~ssd rather than dc1. While both sites are up this is harmless, because only the number of distinct buckets is checked.

In degraded stretch mode the monitors set peering_crush_mandatory_member to the real bucket of the surviving site. The shadow ID never matches it, so every PG of such a pool goes inactive (undersized+peered). After the lost site returns, the PGs stay clean+peered, and the cluster stays in recovering stretch mode indefinitely until ceph osd force_healthy_stretch_mode --yes-i-really-mean-it is run.

Reproduced on 18.2.8 with vstart: two sites, take <site> class ssd rules, and a control pool whose rule has no class. With one site killed, the control pool stayed active and the class-rule pools had 0/16 PGs active. They were still 0/16 five minutes after the site came back. This matches a production outage on a customer stretch cluster.

The cause is that pg_pool_t::stretch_set_can_peer() and PeeringState::calc_replicated_acting_stretch() use CrushWrapper::get_parent_of_type(osd, barrier, rule), which returns buckets from the rule's take roots, including shadow roots.

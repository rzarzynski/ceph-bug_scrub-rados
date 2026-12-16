When a PG of an EC pool over zones peers, calc_ec_acting_stretch() tries every way of assigning blocks to zones, and for each one calls acting_set_writeable(), which finds each OSD's zone by walking every OSD under the pool's CRUSH rule. So choosing an acting set costs one cluster-wide walk per candidate layout: 7 for 2 zones, 34 for 3, 209 for 4, and each choose_acting() searches twice. After a zone failure every PG peers again, so this may add up on a cluster with thousands of OSDs. The cost has not been measured.

Working out each OSD's zone once per calc_ec_acting_stretch() call, and counting current shards per zone from that, would avoid it.

https://github.com/ceph/ceph/pull/73724 adds the writeable check per layout.

Raised by Claude Code

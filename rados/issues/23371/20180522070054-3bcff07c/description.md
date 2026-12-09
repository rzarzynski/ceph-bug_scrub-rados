we are having a 5 node cluster with 5 mons and 120 OSDs equally distributed. 

As part of our resiliency test we made cluster network of one node down. OSDs of that node are not down immediately, it flapping. OSDs which marked down are booting back up. it is taking too much time for all OSDs to go down and during this entire period, ceph is not able to write anything.

This issue is faced only in Luminous.

Attaching ceph.conf

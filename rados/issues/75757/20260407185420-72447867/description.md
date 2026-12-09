When I saw @ksirivad 's presentation at Ceph Day Raleigh regarding avoiding flapping in a 3-site stretch cluster, it immediately occurred to me that his work might be leveraged to address a similar issue.

When a replication network is deployed, a fault there but not on the public network can be problematic. OSDs can't heartbeat each other, so they tell the mons that each other are down.  The mons mark down and send out a new OSD map, the OSDs get that over the public network and tell the mons I'm not dead yet, really I'm feeling much better.  So the mons send another map.  The cycle repeats.  flap flap flap.

This is part of why I usually recommend against deploying a cluster network.

This tracker item is to promote the integration of Junior's scoring work with the existing yet difficult to understand reporters options to mitigate OSD flapping when there is a fault on the optional cluster network.

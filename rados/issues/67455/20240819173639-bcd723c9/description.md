https://github.com/ceph/ceph/commit/e1dc3fd300999dd35530ce619fd433094365d6cd
This commit add neighbor peers to ensure the heartbeart net is a fully-connected graph.
Why we must ensure the heartbeart net is a fully-connected graph?

https://github.com/ceph/ceph/commit/bcc11541b86762d5821b24ef220b6ef079da2515
This commit add extra peers to meet the subtree level condition.
When the subtree level condition is met，there is no need to randomly select extra peers.

https://github.com/ceph/ceph/commit/991354f17c061ef1a186e4858c6fb892128d4c6d
This commit add more heartbeat peers from different subtrees.
When crush type >=1,osd will will not choose any other OSDs on the same host except for two neighbors.
When crush type is osd,the get_random_up_osds_by_subtree func will not work.

Hello, 

While using Kraken, i have seen the status change to ERR but in luminous we do not see the status of ceph change to ERROR from WARN in failure cases..

Environment used - 3 node cluster
Erasure Coding - 2+1

Steps :

1. I have stopped osds on all the three nodes using _systemctl stop ceph-osd.target_

2. In this state, All read/write failed to the cluster. I expected the status to change to ERR since no read/write is possible at this state. But after 15 minutes, i could see the status was still as WARN and not ERR. (copied ceph status below)





  cluster:
    id:     c36fb424-038a-4c38-84a4-1469481ad5c8
    health: HEALTH_WARN
            26 osds down
            2 hosts (24 osds) down
            Reduced data availability: 362 pgs inactive, 1024 pgs down
            Degraded data redundancy: 1024 pgs unclean

  services:
    mon: 3 daemons, quorum pl12-cn1,pl12-cn2,pl12-cn3
    mgr: pl12-cn3(active), standbys: pl12-cn2, pl12-cn1
    osd: 36 osds: 10 up, 36 in

  data:
    pools:   1 pools, 1024 pgs
    objects: 1512 objects, 2607 MB
    usage:   44427 MB used, 196 TB / 196 TB avail
    pgs:     100.000% pgs not active
             869 down
             155 stale+down




Also one more thing i noticed in this status is that, even though no osd processes were running on the system , the status still shows as *_10 up_*. It did not change to *_0 up._* . Is this the expected?

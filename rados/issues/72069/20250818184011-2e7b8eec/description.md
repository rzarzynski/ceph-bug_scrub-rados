Description of problem:

PGs (Placement Groups) enter an inactive state for a significant duration when stretch mode is re-enabled after having been disabled, they eventually recover to active+clean.
Attached mon logs with debug_mon and primary OSD logs with debug_osd set to 30. Test start time stamp:- Thu Jul 10 05:28:33 UTC 2025 

Mon logs:- http://magna002.ceph.redhat.com/cephci-jenkins/vipin-runs/depressa004.log
OSD logs:- http://magna002.ceph.redhat.com/cephci-jenkins/vipin-runs/ceph-osd.12.log.gz 

Steps to Reproduce:
1. Enable stretch mode in ceph cluster with 3 hosts in each DC + tiebreaker mon 
    ceph mon enable_stretch_mode depressa002 stretch_rule datacenter
2. Write IO to the cluster
3. Revert stretch mode using below command and wait till all PGs reach active+clean state
    ceph mon disable_stretch_mode --yes-i-really-mean-it
4. Re-enable stretch mode 
    ceph mon enable_stretch_mode depressa002 stretch_rule datacenter
5. PGs enter inactive state for long duration and then reach active+clean state. 

[root@depressa010 ~]# ceph -s
  cluster:
    id:     b141fe32-4bee-11f0-8f36-ac1f6b5628fe
    health: HEALTH_OK

  services:
    mon: 5 daemons, quorum depressa002,depressa007,depressa006,depressa003,depressa004 (age 18m) [leader: depressa004]
    mgr: depressa002.huycpa(active, since 22h), standbys: depressa007.egapbe, depressa006.kjjjkj, depressa003.xbzgxo, depressa004.vvghyy
    mds: 1/1 daemons up, 1 standby
    osd: 60 osds: 60 up (since 21h), 60 in (since 21h)
    rgw: 2 daemons active (2 hosts, 1 zones)

  data:
    volumes: 1/1 healthy
    pools:   11 pools, 1873 pgs
    objects: 396.59k objects, 1.5 TiB
    usage:   6.0 TiB used, 56 TiB / 61 TiB avail
    pgs:     1873 active+clean

  io:
    client:   170 B/s rd, 0 op/s rd, 0 op/s wr

Thu Jul 10 05:04:24 UTC 2025

[root@depressa010 ~]# ceph osd tree
ID   CLASS  WEIGHT    TYPE NAME                 STATUS  REWEIGHT  PRI-AFF
 -1         61.46393  root default
 -3         30.73196      datacenter DC1
 -2         10.24399          host depressa003
  1    ssd   1.02440              osd.1             up   1.00000  1.00000
  4    ssd   1.02440              osd.4             up   1.00000  1.00000
  7    ssd   1.02440              osd.7             up   1.00000  1.00000
 10    ssd   1.02440              osd.10            up   1.00000  1.00000
 13    ssd   1.02440              osd.13            up   1.00000  1.00000
 16    ssd   1.02440              osd.16            up   1.00000  1.00000
 20    ssd   1.02440              osd.20            up   1.00000  1.00000
 23    ssd   1.02440              osd.23            up   1.00000  1.00000
 26    ssd   1.02440              osd.26            up   1.00000  1.00000
 29    ssd   1.02440              osd.29            up   1.00000  1.00000
-11         10.24399          host depressa004
  2    ssd   1.02440              osd.2             up   1.00000  1.00000
  5    ssd   1.02440              osd.5             up   1.00000  1.00000
  8    ssd   1.02440              osd.8             up   1.00000  1.00000
 11    ssd   1.02440              osd.11            up   1.00000  1.00000
 14    ssd   1.02440              osd.14            up   1.00000  1.00000
 18    ssd   1.02440              osd.18            up   1.00000  1.00000
 21    ssd   1.02440              osd.21            up   1.00000  1.00000
 24    ssd   1.02440              osd.24            up   1.00000  1.00000
 27    ssd   1.02440              osd.27            up   1.00000  1.00000
 30    ssd   1.02440              osd.30            up   1.00000  1.00000
 -5         10.24399          host depressa005
  0    ssd   1.02440              osd.0             up   1.00000  1.00000
  3    ssd   1.02440              osd.3             up   1.00000  1.00000
  6    ssd   1.02440              osd.6             up   1.00000  1.00000
  9    ssd   1.02440              osd.9             up   1.00000  1.00000
 12    ssd   1.02440              osd.12            up   1.00000  1.00000
 15    ssd   1.02440              osd.15            up   1.00000  1.00000
 19    ssd   1.02440              osd.19            up   1.00000  1.00000
 22    ssd   1.02440              osd.22            up   1.00000  1.00000
 25    ssd   1.02440              osd.25            up   1.00000  1.00000
 28    ssd   1.02440              osd.28            up   1.00000  1.00000
 -7         30.73196      datacenter DC2
 -6         10.24399          host depressa006
 17    ssd   1.02440              osd.17            up   1.00000  1.00000
 31    ssd   1.02440              osd.31            up   1.00000  1.00000
 32    ssd   1.02440              osd.32            up   1.00000  1.00000
 33    ssd   1.02440              osd.33            up   1.00000  1.00000
 34    ssd   1.02440              osd.34            up   1.00000  1.00000
 35    ssd   1.02440              osd.35            up   1.00000  1.00000
 36    ssd   1.02440              osd.36            up   1.00000  1.00000
 37    ssd   1.02440              osd.37            up   1.00000  1.00000
 38    ssd   1.02440              osd.38            up   1.00000  1.00000
 39    ssd   1.02440              osd.39            up   1.00000  1.00000
 -8         10.24399          host depressa007
 50    ssd   1.02440              osd.50            up   1.00000  1.00000
 51    ssd   1.02440              osd.51            up   1.00000  1.00000
 52    ssd   1.02440              osd.52            up   1.00000  1.00000
 53    ssd   1.02440              osd.53            up   1.00000  1.00000
 54    ssd   1.02440              osd.54            up   1.00000  1.00000
 55    ssd   1.02440              osd.55            up   1.00000  1.00000
 56    ssd   1.02440              osd.56            up   1.00000  1.00000
 57    ssd   1.02440              osd.57            up   1.00000  1.00000
 58    ssd   1.02440              osd.58            up   1.00000  1.00000
 59    ssd   1.02440              osd.59            up   1.00000  1.00000
 -9         10.24399          host depressa009
 40    ssd   1.02440              osd.40            up   1.00000  1.00000
 41    ssd   1.02440              osd.41            up   1.00000  1.00000
 42    ssd   1.02440              osd.42            up   1.00000  1.00000
 43    ssd   1.02440              osd.43            up   1.00000  1.00000
 44    ssd   1.02440              osd.44            up   1.00000  1.00000
 45    ssd   1.02440              osd.45            up   1.00000  1.00000
 46    ssd   1.02440              osd.46            up   1.00000  1.00000
 47    ssd   1.02440              osd.47            up   1.00000  1.00000
 48    ssd   1.02440              osd.48            up   1.00000  1.00000
 49    ssd   1.02440              osd.49            up   1.00000  1.00000
Thu Jul 10 05:04:30 UTC 2025



[root@depressa010 ~]# ceph mon dump
epoch 50
fsid b141fe32-4bee-11f0-8f36-ac1f6b5628fe
last_changed 2025-07-10T04:46:07.907909+0000
created 2025-06-18T02:48:56.795089+0000
min_mon_release 20 (tentacle)
election_strategy: 3
0: [v2:10.1.172.202:3300/0,v1:10.1.172.202:6789/0] mon.depressa002; crush_location {datacenter=tiebreaker}
1: [v2:10.1.172.207:3300/0,v1:10.1.172.207:6789/0] mon.depressa007; crush_location {datacenter=DC2}
2: [v2:10.1.172.206:3300/0,v1:10.1.172.206:6789/0] mon.depressa006; crush_location {datacenter=DC2}
3: [v2:10.1.172.203:3300/0,v1:10.1.172.203:6789/0] mon.depressa003; crush_location {datacenter=DC1}
4: [v2:10.1.172.204:3300/0,v1:10.1.172.204:6789/0] mon.depressa004; crush_location {datacenter=DC1}
dumped monmap epoch 50
Thu Jul 10 05:17:01 UTC 2025


[root@depressa010 ~]# ceph df
--- RAW STORAGE ---
CLASS    SIZE   AVAIL     USED  RAW USED  %RAW USED
ssd    61 TiB  56 TiB  6.0 TiB   6.0 TiB       9.69
TOTAL  61 TiB  56 TiB  6.0 TiB   6.0 TiB       9.69

--- POOLS ---
POOL                         ID   PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr                          1     1   31 MiB        5   94 MiB      0     17 TiB
.rgw.root                     6    32   62 KiB       13  348 KiB      0     17 TiB
test_zone.rgw.log             7    32  141 KiB      339  2.4 MiB      0     17 TiB
test_zone.rgw.control         8    32   86 KiB        8  259 KiB      0     17 TiB
test_zone.rgw.meta            9    32  251 KiB        9  849 KiB      0     17 TiB
test_zone.rgw.buckets.index  10    32  1.4 MiB       33  4.1 MiB      0     17 TiB
test_zone.rgw.buckets.data   11   512  188 GiB   48.32k  564 GiB   1.08     17 TiB
cephfs.cephfs_nfs.meta       12    16  185 MiB       60  554 MiB      0     17 TiB
cephfs.cephfs_nfs.data       13  1024  552 GiB  145.38k  1.6 TiB   3.10     17 TiB
.nfs                         14   128  790 GiB  202.22k  2.3 TiB   4.37     17 TiB
revert_scenario_1_pool       16    32  891 MiB      200  2.6 GiB      0     17 TiB
Thu Jul 10 05:23:43 UTC 2025



[root@depressa010 ~]# ceph osd pool ls detail
pool 1 '.mgr' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 1 pgp_num 1 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 pg_num_max 32 pg_num_min 1 application mgr read_balance_score 60.00
pool 6 '.rgw.root' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 application rgw read_balance_score 5.63
pool 7 'test_zone.rgw.log' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 application rgw read_balance_score 5.65
pool 8 'test_zone.rgw.control' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 application rgw read_balance_score 5.60
pool 9 'test_zone.rgw.meta' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 pg_autoscale_bias 4 application rgw read_balance_score 5.62
pool 10 'test_zone.rgw.buckets.index' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 pg_autoscale_bias 4 application rgw read_balance_score 3.75
pool 11 'test_zone.rgw.buckets.data' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 512 pgp_num 512 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool,bulk stripe_width 0 application rgw read_balance_score 1.76
pool 12 'cephfs.cephfs_nfs.meta' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 16 pgp_num 16 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool stripe_width 0 pg_autoscale_bias 4 pg_num_min 16 recovery_priority 5 application cephfs read_balance_score 7.55
pool 13 'cephfs.cephfs_nfs.data' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 1024 pgp_num 1024 autoscale_mode on last_change 25260 lfor 15316/15316/15316 flags hashpspool,bulk stripe_width 0 application cephfs read_balance_score 1.52
pool 14 '.nfs' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 128 pgp_num 128 autoscale_mode on last_change 25260 lfor 15316/15316/18978 flags hashpspool stripe_width 0 application nfs read_balance_score 3.28
pool 16 'revert_scenario_1_pool' replicated size 3 min_size 2 crush_rule 2 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 25260 lfor 0/0/20624 flags hashpspool stripe_width 0 application rados read_balance_score 5.65

Thu Jul 10 05:23:57 UTC 2025


[root@depressa010 ~]# ceph osd crush rule dump test_rule
{
    "rule_id": 2,
    "rule_name": "test_rule",
    "type": 1,
    "steps": [
        {
            "op": "take",
            "item": -1,
            "item_name": "default"
        },
        {
            "op": "chooseleaf_firstn",
            "num": 0,
            "type": "host"
        },
        {
            "op": "emit"
        }
    ]
}
Thu Jul 10 05:24:11 UTC 2025


[root@depressa010 ~]# ceph osd crush rule dump stretch_rule
{
    "rule_id": 1,
    "rule_name": "stretch_rule",
    "type": 1,
    "steps": [
        {
            "op": "take",
            "item": -1,
            "item_name": "default"
        },
        {
            "op": "choose_firstn",
            "num": 0,
            "type": "datacenter"
        },
        {
            "op": "chooseleaf_firstn",
            "num": 2,
            "type": "host"
        },
        {
            "op": "emit"
        }
    ]
}

[root@depressa010 ~]# ceph mon enable_stretch_mode depressa002 stretch_rule datacenter
Thu Jul 10 05:28:33 UTC 2025


[root@depressa010 ~]# ceph -s
  cluster:
    id:     b141fe32-4bee-11f0-8f36-ac1f6b5628fe
    stretch_mode: ENABLED
    health: HEALTH_WARN
            Reduced data availability: 59 pgs inactive
            Degraded data redundancy: 525467/1586364 objects degraded (33.124%), 1615 pgs degraded, 1616 pgs undersized

  services:
    mon: 5 daemons, quorum depressa002,depressa007,depressa006,depressa003,depressa004 (age 99s) [leader: depressa004]
    mgr: depressa002.huycpa(active, since 23h), standbys: depressa007.egapbe, depressa006.kjjjkj, depressa003.xbzgxo, depressa004.vvghyy
    mds: 1/1 daemons up, 1 standby
    osd: 60 osds: 60 up (since 22h), 60 in (since 22h); 1611 remapped pgs
    rgw: 2 daemons active (2 hosts, 1 zones)

  data:
    volumes: 1/1 healthy
    pools:   11 pools, 1873 pgs
    objects: 396.59k objects, 1.5 TiB
    usage:   6.1 TiB used, 55 TiB / 61 TiB avail
    pgs:     3.150% pgs not active
             525467/1586364 objects degraded (33.124%)
             226160/1586364 objects misplaced (14.257%)
             916 active+recovery_wait+undersized+degraded+remapped
             631 active+undersized+degraded+remapped+backfill_wait
             254 active+clean
             59  undersized+degraded+remapped+backfill_wait+peered
             6   active+recovering+undersized+degraded+remapped
             3   active+recovery_wait+degraded
             3   active+recovery_wait+undersized+remapped
             1   active+undersized+remapped

  io:
    client:   510 B/s rd, 0 op/s rd, 0 op/s wr
    recovery: 786 MiB/s, 202 objects/s

Thu Jul 10 05:30:18 UTC 2025

[root@depressa010 ~]# ceph config set osd osd_max_backfills 16
Thu Jul 10 05:36:21 UTC 2025

[root@depressa010 ~]# ceph config set osd osd_recovery_max_active 16
Thu Jul 10 05:36:29 UTC 2025

[root@depressa010 ~]# ceph -s
  cluster:
    id:     b141fe32-4bee-11f0-8f36-ac1f6b5628fe
    stretch_mode: ENABLED
    health: HEALTH_WARN
            Reduced data availability: 5 pgs inactive
            Degraded data redundancy: 15907/1586364 objects degraded (1.003%), 32 pgs degraded, 32 pgs undersized

  services:
    mon: 5 daemons, quorum depressa002,depressa007,depressa006,depressa003,depressa004 (age 22m) [leader: depressa004]
    mgr: depressa002.huycpa(active, since 23h), standbys: depressa007.egapbe, depressa006.kjjjkj, depressa003.xbzgxo, depressa004.vvghyy
    mds: 1/1 daemons up, 1 standby
    osd: 60 osds: 60 up (since 22h), 60 in (since 22h); 31 remapped pgs
    rgw: 2 daemons active (2 hosts, 1 zones)

  data:
    volumes: 1/1 healthy
    pools:   11 pools, 1873 pgs
    objects: 396.59k objects, 1.5 TiB
    usage:   7.6 TiB used, 54 TiB / 61 TiB avail
    pgs:     0.320% pgs not active
             15907/1586364 objects degraded (1.003%)
             11860/1586364 objects misplaced (0.748%)
             1840 active+clean
             27   active+undersized+degraded+remapped+backfilling
             5    undersized+degraded+remapped+backfilling+peered
             1    peering

  io:
    client:   170 B/s rd, 0 op/s rd, 0 op/s wr
    recovery: 958 MiB/s, 239 objects/s

Thu Jul 10 05:51:18 UTC 2025

All PGs eventually reached active+clean after an hour or so by overriding osd_max_backfills and osd_recovery_max_active to 16.


Version-Release number of selected component (if applicable):
[root@depressa010 ~]# ceph versions
{
    "mon": {
        "ceph version 20.0.0-2453-ga40ac658 (a40ac658095eb3b38c62b24ff07efe1fb790b5c3) tentacle (dev - RelWithDebInfo)": 5
    },
    "mgr": {
        "ceph version 20.0.0-2453-ga40ac658 (a40ac658095eb3b38c62b24ff07efe1fb790b5c3) tentacle (dev - RelWithDebInfo)": 5
    },
    "osd": {
        "ceph version 20.0.0-2453-ga40ac658 (a40ac658095eb3b38c62b24ff07efe1fb790b5c3) tentacle (dev - RelWithDebInfo)": 60
    },
    "mds": {
        "ceph version 20.0.0-2453-ga40ac658 (a40ac658095eb3b38c62b24ff07efe1fb790b5c3) tentacle (dev - RelWithDebInfo)": 2
    },
    "rgw": {
        "ceph version 20.0.0-2453-ga40ac658 (a40ac658095eb3b38c62b24ff07efe1fb790b5c3) tentacle (dev - RelWithDebInfo)": 2
    },
    "overall": {
        "ceph version 20.0.0-2453-ga40ac658 (a40ac658095eb3b38c62b24ff07efe1fb790b5c3) tentacle (dev - RelWithDebInfo)": 74
    }
}

Additional info:

-> PG acting set did contain 2 OSDs which is equal min_size of the pool and the OSDs were part of acting set when PG was in active+clean
state. PG still entered inactive state when stretch mode was enabled.

Details of PG 11.1fb 
before enabling stretch mode:
Acting set [12,1,5]
Up set [12,1,5]

After enabling stretch mode:
Acting set [12,1]  
Up set [12,1,51,33]

After PG reached active+clean state:
Acting set [12,1,51,33]
Up set [12,1,51,33]

-> We have observed similar behavior when we reverted to default CRUSH rule and non-default CRUSH rule.

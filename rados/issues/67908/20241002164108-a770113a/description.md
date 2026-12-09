After update from 18.2.2 to Ceph reef 18.2.4 ?

We have pool with size 3 (crush map 2 copies in first dc , 1 copy in second ) replicated between datacenter. When we put host in maintenance in datacenter with 1 copy (not primary) pool is unavailable - why ? How to prevent it or fix ?

2 nodes in each dc + witness 

pool 13 'VolumesStandardW2' replicated size 3 min_size 2 crush_rule 4 object_hash rjenkins pg_num 256 pgp_num 256 autoscale_mode on last_change 6257 lfor 0/2232/2230 flags hashpspool,selfmanaged_snaps stripe_width 0 application rbd read_balance_score 2.30

Policy

take W2

chooseleaf firstn 2 type host

emit

take W1

chooseleaf firstn -1 type host

emit

            1 host is in maintenance mode
            1/5 mons down, quorum ceph01,ceph03,ceph04,cephw01
            3 osds down
            1 OSDs or CRUSH {nodes, device-classes} have {NOUP,NODOWN,NOIN,NOOUT} flags set
            1 host (3 osds) down
            Reduced data availability: 67 pgs inactive
            Degraded data redundancy: 203716/779216 objects degraded (26.144%), 324 pgs degraded, 356 pgs undersized

    pgs:     16.067% pgs not active
             203716/779216 objects degraded (26.144%)
             257 active+undersized+degraded
             67  undersized+degraded+peered
             61  active+clean
             32  active+undersized


[WRN] HOST_IN_MAINTENANCE: 1 host is in maintenance mode

[WRN] PG_AVAILABILITY: Reduced data availability: 137 pgs inactive

pg 12.5c is stuck undersized for 2m, current state active+undersized+degraded, last acting [1,9]

pg 12.5d is stuck undersized for 2m, current state active+undersized+degraded, last acting [0,6]

pg 12.5e is stuck undersized for 2m, current state active+undersized+degraded, last acting [2,11]

pg 12.5f is stuck undersized for 2m, current state active+undersized+degraded, last acting [2,9]

pg 13.0 is stuck inactive for 2m, current state undersized+degraded+peered, last acting [7,11]

pg 13.1 is stuck inactive for 2m, current state undersized+degraded+peered, last acting [8,9]

pg 13.2 is stuck inactive for 2m, current state undersized+degraded+peered, last acting [11,6]

pg 13.4 is stuck inactive for 2m, current state undersized+degraded+peered, last acting [9,6]

ceph balancer status

{

"active": true,

"last_optimize_duration": "0:00:00.000198",

"last_optimize_started": "Wed Sep 4 13:03:53 2024",

"mode": "upmap",

"no_optimization_needed": true,

"optimize_result": "Some objects (0.261574) are degraded; try again later",

"plans": []

When using 2 copy in each datacenter it works after put 1 node in maintenance

    pgs:     208489/789217 objects degraded (26.417%)
             385 active+undersized+degraded
             32  active+undersized

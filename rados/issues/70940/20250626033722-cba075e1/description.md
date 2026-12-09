Despite the absence of active operations, the cluster generating 'OSD(s) experiencing slow operations in BlueStore' warnings

*ceph status:*

<pre>
  [ceph: root@ceph-bharath-rd-y9gl43-node1-installer /]# ceph -s
     cluster:
       id:     165c7122-19ee-11f0-8f94-fa163ebf728e
       health: HEALTH_WARN
            1 OSD(s) experiencing slow operations in BlueStore
 
  services:
    mon: 3 daemons, quorum ceph-bharath-rd-y9gl43-node1-installer,ceph-bharath-rd-y9gl43-node6,ceph-bharath-rd-y9gl43-node2 (age 14h) [leader: ceph-bharath-rd-y9gl43-node1-installer]
    mgr: ceph-bharath-rd-y9gl43-node1-installer.gemclm(active, since 14h), standbys: ceph-bharath-rd-y9gl43-node6.yjkptj, ceph-bharath-rd-y9gl43-node2.znbmaj
    mds: 1/1 daemons up, 1 standby
    osd: 15 osds: 15 up (since 14h), 15 in (since 14h)
    rgw: 2 daemons active (2 hosts, 1 zones)
 
  data:
    volumes: 1/1 healthy
    pools:   8 pools, 689 pgs
    objects: 158.41k objects, 618 MiB
    usage:   14 GiB used, 361 GiB / 375 GiB avail
    pgs:     689 active+clean
 
[ceph: root@ceph-bharath-rd-y9gl43-node1-installer /]# 

</pre>
*ceph health detail output:*

<pre>
[ceph: root@ceph-bharath-rd-y9gl43-node1-installer /]# ceph health detail
HEALTH_WARN 1 OSD(s) experiencing slow operations in BlueStore
[WRN] BLUESTORE_SLOW_OP_ALERT: 1 OSD(s) experiencing slow operations in BlueStore
     osd.1 observed slow operation indications in BlueStore
[ceph: root@ceph-bharath-rd-y9gl43-node1-installer /]#
</pre>

*OSD.1 log messages:*

<pre>
 ./ceph-osd.1.log:9406:2025-04-15T13:39:05.083+0000 7fc6af5bb640  0 bluestore(/var/lib/ceph/osd/ceph-1) log_latency slow operation observed for kv_commit, latency = 
 360.972961426s
 ./ceph-osd.1.log:9407:2025-04-15T13:39:05.083+0000 7fc6af5bb640  0 bluestore(/var/lib/ceph/osd/ceph-1) log_latency slow operation observed for kv_sync, latency = 
 360.972961426s
 ./ceph-osd.1.log:9408:2025-04-15T13:39:05.083+0000 7fc6afdbc640  0 bluestore(/var/lib/ceph/osd/ceph-1) log_latency_fn slow operation observed for _txc_committed_kv, 
 latency = 360.973236084s, txc = 0x5640d00b7b00, txc bytes = 1359, txc ios = 1, txc cost = 671359, txc onodes = 1, DB updates = 3, DB bytes = 1056, cost max = 95489036 
 on 2025-04-15T11:52:14.057789+0000, txc max = 199 on 2025-04-15T11:52:17.932035+0000
 ./ceph-osd.1.log:9409:2025-04-15T13:39:05.156+0000 7fc6afdbc640  0 bluestore(/var/lib/ceph/osd/ceph-1) log_latency_fn slow operation observed for _txc_committed_kv, 
 latency = 361.044677734s, txc = 0x5640cd83f500, txc bytes = 662, txc ios = 1, txc cost = 670662, txc onodes = 0, DB updates = 2, DB bytes = 487, cost max = 95489036 on 
 2025-04-15T11:52:14.057789+0000, txc max = 199 on 2025-04-15T11:52:17.932035+0000
 ./ceph-osd.1.log:9410:2025-04-15T13:39:05.156+0000 7fc6afdbc640  0 bluestore(/var/lib/ceph/osd/ceph-1) log_latency_fn slow operation observed for _txc_committed_kv, 
 latency = 359.870391846s, txc = 0x5640cf8ea300, txc bytes = 1344, txc ios = 1, txc cost = 671344, txc onodes = 1, DB updates = 3, DB bytes = 1041, cost max = 95489036 
 on 2025-04-15T11:52:14.057789+0000, txc max = 199 on 2025-04-15T11:52:17.932035+0000
 ./ceph-osd.1.log:9411:2025-04-15T13:39:05.156+0000 7fc6afdbc640  0 bluestore(/var/lib/ceph/osd/ceph-1) log_latency_fn slow operation observed for _txc_committed_kv, 
 latency = 359.161102295s, txc = 0x5640ce768000, txc bytes = 666, txc ios = 1, txc cost = 670666, txc onodes = 0, DB updates = 2, DB bytes = 491, cost max = 95489036 on 
 2025-04-15T11:52:14.057789+0000, txc max = 199 on 2025-04-15T11:52:17.932035+0000
</pre>


*OSD latency:*

 Compared with few other OSDs, the latencies and OSD.1 latency is less than few other OSDs.

<pre>
[ceph: root@ceph-bharath-rd-y9gl43-node4 /]# for id in 1 4 7 10 13; do echo "osd.$id:"; ceph daemon osd.$id perf dump | jq '.osd.op_latency'; echo ""; done
osd.1:
{
  "avgcount": 25235,
  "sum": 23.577739465,
  _"avgtime": 0.000934326_
}

osd.4:
{
  "avgcount": 32063,
  "sum": 56.720543530,
  "avgtime": 0.001769034
}

osd.7:
{
  "avgcount": 26756,
  "sum": 31.719847707,
  "avgtime": 0.001185522
}

osd.10:
{
  "avgcount": 2493,
  "sum": 11.280198072,
  "avgtime": 0.004524748
}

osd.13:
{
  "avgcount": 22145,
  "sum": 9.917323164,
  "avgtime": 0.000447835
}

[ceph: root@ceph-bharath-rd-y9gl43-node4 /]#
[ceph: root@ceph-bharath-rd-y9gl43-node3 /]# for id in 2 5 9 12 14; do echo "osd.$id:"; ceph daemon osd.$id perf dump | jq '.osd.op_latency'; echo ""; done
osd.2:
{
  "avgcount": 8363,
  "sum": 401.449927385,
  "avgtime": 0.048003100
}

osd.5:
{
  "avgcount": 27311,
  "sum": 33.258281079,
  "avgtime": 0.001217761
}

osd.9:
{
  "avgcount": 0,
  "sum": 0E-9,
  "avgtime": 0E-9
}

osd.12:
{
  "avgcount": 4448,
  "sum": 24.328968500,
  "avgtime": 0.005469642
}

osd.14:
{
  "avgcount": 4173,
  "sum": 382.284569467,
  "avgtime": 0.091609050
}

[ceph: root@ceph-bharath-rd-y9gl43-node3 /]# 
[ceph: root@ceph-bharath-rd-y9gl43-node5 /]# for id in 0 3 6 8 11; do echo "osd.$id:"; ceph daemon osd.$id perf dump | jq '.osd.op_latency'; echo ""; done
osd.0:
{
  "avgcount": 12664,
  "sum": 60.724925038,
  "avgtime": 0.004795082
}

osd.3:
{
  "avgcount": 182823,
  "sum": 1491.646281311,
  "avgtime": 0.008158964
}

osd.6:
{
  "avgcount": 24030,
  "sum": 20.700211876,
  "avgtime": 0.000861432
}

osd.8:
{
  "avgcount": 22428,
  "sum": 10.890438313,
  "avgtime": 0.000485573
}

osd.11:
{
  "avgcount": 46967,
  "sum": 30.305259344,
  "avgtime": 0.000645245
}

[ceph: root@ceph-bharath-rd-y9gl43-node5 /]#

</pre>
*CEPH Version*

<pre>
[ceph: root@ceph-bharath-rd-y9gl43-node1-installer /]# ceph -v
ceph version 20.0.0-1258-g11c57981 (11c5798140ee86d0e0363859fc81b55209021844) tentacle (dev)
[ceph: root@ceph-bharath-rd-y9gl43-node1-installer /]#

</pre>

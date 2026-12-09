The PG split is increasing the NUMFAILURES in the availability-status output

<pre>
[root@ceph-bharath-rd-jvdkgc-node6 ~]# ceph osd pool availability-status
POOL       UPTIME  DOWNTIME  NUMFAILURES  MTBF  MTTR  SCORE     AVAILABLE
.mgr           3h        0s            0    0s    0s         1          1
test_pool      3h        2s            2  106m    1s  0.999844          1
[root@ceph-bharath-rd-jvdkgc-node6 ~]# ceph -v
ceph version 20.0.0-2901-g1415a1aa (1415a1aa62f7885608edd0c826f2d1dede4e2dc5) tentacle (rc)
[root@ceph-bharath-rd-jvdkgc-node6 ~]# 

</pre>

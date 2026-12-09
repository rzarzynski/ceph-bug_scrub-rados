Environment - 
5 node Nautilus cluster
67 OSDs per node - 4TB HDD per OSD

We are trying a use case where we shut down the private interface on one of the nodes and check the status of the cluster. After the private interface is shutdown and all OSDs respective to the node are marked as down, we are constantly seeing 'slow ops' reported. We did the same use case in Luminous as well. But we didnt see this issue then. 

 
The interface of CN1 was shut down at Mon Sep 23 16:58:38 UTC 2019. 
At 2019-09-23 17:01:40 it is reported that 1 host is down(67 osds down).
But until we start the interface at Mon Sep 23 17:26:40 UTC 2019 we are continuously seeing these slow ops messages. 

We also see that the OSDs are being reported failed and then getting cancelled often like below even after the log reported that 1 host is down. 

2019-09-23 17:10:05.713754 mon.cn1 (mon.0) 144660 : cluster [DBG] osd.257 reported failed by osd.42
2019-09-23 17:10:08.563028 mon.cn1 (mon.0) 144987 : cluster [DBG] osd.257 failure report canceled by osd.39
2019-09-23 17:10:09.812303 mon.cn1 (mon.0) 145132 : cluster [DBG] osd.257 failure report canceled by osd.42

Attaching the respective ceph log, ceph conf and ceph osd tree output

/a/skanta-2026-05-08_15:13:51-rados-wip-bharath12-testing-2026-05-08-0859-squid-distro-default-trial/199278

Test Description:
 rados/basic/{ceph clusters/{fixed-2 openstack} mon_election/connectivity msgr-failures/few msgr/async objectstore/bluestore-comp-lz4 rados supported-random-distro$/{ubuntu_latest} tasks/rados_striper} 

The test failed as slow op was detected during the course of the test.

The op which was eventually flagged as a slow op was dequeued just after the ceph_test_rados_striper_api_striping was started:

<pre>
2026-05-08T15:43:17.658 DEBUG:teuthology.orchestra.run.trial054:> sudo TESTDIR=/home/ubuntu/cephtest bash -c ceph_test_rados_striper_api_striping
2026-05-08T15:43:17.716 INFO:teuthology.orchestra.run.trial054.stdout:Running main() from gmock_main.cc
2026-05-08T15:43:17.716 INFO:teuthology.orchestra.run.trial054.stdout:[==========] Running 60 tests from 1 test suite.
2026-05-08T15:43:17.716 INFO:teuthology.orchestra.run.trial054.stdout:[----------] Global test environment set-up.
2026-05-08T15:43:17.716 INFO:teuthology.orchestra.run.trial054.stdout:[----------] 60 tests from SimpleStriping/StriperTestRT
2026-05-08T15:43:19.657 INFO:teuthology.orchestra.run.trial054.stdout:[ RUN      ] SimpleStriping/StriperTestRT.StripedRoundtrip/0
</pre>

The op was dequeued by osd.6 which was eventually put into the slot_waiter queue as the PG was in creating+peering state shown below:

<pre>
2026-05-08T15:43:19.667+0000 7f2820607640 10 osd.6 35 dequeue_op osd_op(client.4518.0:75 7.c 7.383b18c (undecoded) ondisk+read+known_if_redirected+supports_pool_eio e35) v9 prio 63 cost 0 latency 0.000043 osd_op(client.4518.0:75 7.c 7.383b18c (undecoded) ondisk+read+known_if_redirected+supports_pool_eio e35) v9 pg pg[7.c( empty local-lis/les=0/0 n=0 ec=34/34 lis/c=0/0 les/c/f=0/0/0 sis=34) [6,3] r=0 lpr=34 crt=0'0 mlcod 0'0 creating+peering mbc={}]
2026-05-08T15:43:19.667+0000 7f282460f640 20 osd.6 op_wq(4) _process empty q, waiting
2026-05-08T15:43:19.667+0000 7f2820607640 10 osd.6 35 maybe_share_map: con 10.20.193.54:0/396083465 updating session's projected_epoch from 0 to ping map epoch of 35
2026-05-08T15:43:19.667+0000 7f2820607640 10 osd.6 35 maybe_share_map: con 10.20.193.54:0/396083465 our osdmap epoch of 35 is not newer than session's projected_epoch of 35
2026-05-08T15:43:19.667+0000 7f2820607640 10 osd.6 pg_epoch: 35 pg[7.c( empty local-lis/les=0/0 n=0 ec=34/34 lis/c=0/0 les/c/f=0/0/0 sis=34) [6,3] r=0 lpr=34 crt=0'0 mlcod 0'0 creating+peering mbc={}] can_handle_while_inactive: osd_op(client.4518.0:75 7.c 7.383b18c (undecoded) ondisk+read+known_if_redirected+supports_pool_eio e35) v9
2026-05-08T15:43:19.667+0000 7f2820607640 10 osd.6 35 dequeue_op osd_op(client.4518.0:75 7.c 7.383b18c (undecoded) ondisk+read+known_if_redirected+supports_pool_eio e35) v9 finish
2026-05-08T15:43:19.667+0000 7f2820607640 20 osd.6 op_wq(4) _process empty q, waiting

...

2026-05-08T15:43:20.635+0000 7f2843b0d640  7 osd.6 35 handle_fast_pg_create pg_create2(e36 {7.c=34,2026-05-08T15:43:18.633148+0000}) from mon.1
2026-05-08T15:43:20.635+0000 7f2843b0d640 20 osd.6 35 handle_fast_pg_create 7.c e34@2026-05-08T15:43:18.633148+0000 history ec=34/34 lis/c=0/0 les/c/f=0/0/0 sis=34 pi ([0,0] all_participants={} intervals=[])
2026-05-08T15:43:20.635+0000 7f2843b0d640 15 osd.6 35 enqueue_peering_evt 7.c epoch_sent: 36 epoch_requested: 36 NullEvt +create_info
2026-05-08T15:43:20.635+0000 7f2843b0d640 20 osd.6 op_wq(4) _enqueue OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36)
2026-05-08T15:43:20.635+0000 7f282460f640 20 osd.6 op_wq(4) _process 7.c to_process <> waiting <> waiting_peering {}
2026-05-08T15:43:20.635+0000 7f282460f640 20 osd.6 op_wq(4) _process OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36) queued
2026-05-08T15:43:20.635+0000 7f282460f640 20 osd.6 op_wq(4) _process 7.c to_process <OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36)> waiting <> waiting_peering {}
2026-05-08T15:43:20.635+0000 7f282460f640 20 osd.6 op_wq(4) _process OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36) pg 0x5641229e4000
2026-05-08T15:43:20.635+0000 7f282460f640 20 osd.6 op_wq _add_slot_waiter 7.c peering, item epoch is 36, will wait on OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36)

...

2026-05-08T15:43:20.871+0000 7f282460f640 20 osd.6 op_wq(4) _process OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36) queued
2026-05-08T15:43:20.871+0000 7f282460f640 20 osd.6 op_wq(4) _process 7.c to_process <OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36)> waiting <> waiting_peering {}
2026-05-08T15:43:20.871+0000 7f282460f640 20 osd.6 op_wq(4) _process OpSchedulerItem(7.c PGPeeringEvent(epoch_sent: 36 epoch_requested: 36 NullEvt +create_info) class_id 2 prio 255 cost 10 e36) pg 0x5641229e4000

</pre>

The peering event was dequeued for processing, but there's no evidence that it completed:

<pre>
2026-05-08T15:43:20.871+0000 7f282460f640 10 osd.6 pg_epoch: 36 pg[7.c( empty local-lis/les=0/0 n=0 ec=34/34 lis/c=0/0 les/c/f=0/0/0 sis=34) [6,3] r=0 lpr=34 crt=0'0 mlcod 0'0 creating+peering mbc={}] do_peering_event: epoch_sent: 36 epoch_requested: 36 NullEvt
</pre>

Eventually, the client op client.4518.0:75 which was dequeued and added back into the slot_waiter queue timed out and resulted in slow op being reported shown below:

<pre>
2026-05-08T15:43:49.891+0000 7f283992b640 20 slow request osd_op(client.4518.0:75 7.c 7.383b18c (undecoded) ondisk+read+known_if_redirected+supports_pool_eio e35) initiated 2026-05-08T15:43:19.669845+0000 currently waiting for peered
2026-05-08T15:43:49.891+0000 7f283992b640 -1 osd.6 36 get_health_metrics reporting 1 slow ops, oldest is osd_op(client.4518.0:75 7.c 7.383b18c (undecoded) ondisk+read+known_if_redirected+supports_pool_eio e35)
2026-05-08T15:43:49.891+0000 7f283992b640 20 1 slow requests (by type [ 'delayed' : 1 ] most affected pool [ 'test-rados-api-trial054-21904-1' : 1 ])
2026-05-08T15:43:49.891+0000 7f283992b640  0 log_channel(cluster) log [WRN] : 1 slow requests (by type [ 'delayed' : 1 ] most affected pool [ 'test-rados-api-trial054-21904-1' : 1 ])
</pre>

Further analysis is needed to understand why the peering event on PG 7.c was never handled which caused the op on the PG to time out.

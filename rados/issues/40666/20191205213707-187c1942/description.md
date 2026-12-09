<pre>
2019-07-03T15:02:45.590+0000 7f4c85c05700 20 osd.0 op_wq(2) _enqueue OpQueueItem(1.2 PGPeeringEvent(epoch_sent: 14 epoch_requested: 14 NullEvt +create_info) prio 255 cost 10 e14)
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq(2) _process 1.2 (new) to_process <> waiting <> waiting_peering {}
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq(2) _process OpQueueItem(1.2 PGPeeringEvent(epoch_sent: 14 epoch_requested: 14 NullEvt +create_info) prio 255 cost 10 e14) queued
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq(2) _process 1.2 to_process <OpQueueItem(1.2 PGPeeringEvent(epoch_sent: 14 epoch_requested: 14 NullEvt +create_info) prio 255 cost 10 e14)> waiting <> waiting_peering {}
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq(2) _process OpQueueItem(1.2 PGPeeringEvent(epoch_sent: 14 epoch_requested: 14 NullEvt +create_info) prio 255 cost 10 e14) pg 0
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq(2) _process 1.2 map 14 > 6
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq _add_slot_waiter 1.2 peering, item epoch is 14, will wait on OpQueueItem(1.2 PGPeeringEvent(epoch_sent: 14 epoch_requested: 14 NullEvt +create_info) prio 255 cost 10 e14)
2019-07-03T15:02:45.590+0000 7f4c672a2700 20 osd.0 op_wq(2) _process empty q, waiting
2019-07-03T15:02:45.606+0000 7f4c8278d700 10 osd.0 6 tick_without_osd_lock
2019-07-03T15:02:45.606+0000 7f4c8278d700 20 osd.0 6 tick_without_osd_lock max_waiting_epoch 14, requesting new map
</pre>
...but no new map from the mon arrives.

incomplete logging, so can't tell if a subscribe message was sent.

/a/sage-2019-07-03_13:31:15-rados-wip-sage2-testing-2019-07-02-1321-distro-basic-smithi/4089687

description: rados/standalone/{supported-random-distro$/{ubuntu_16.04.yaml} workloads/scrub.yaml}

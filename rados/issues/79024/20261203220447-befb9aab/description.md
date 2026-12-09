rados/thrash: slow op stuck "queued for pg" during morepggrow peering storm with pool_snaps

See attached teuthology debug report on the failed pulpito job. This contains a Bob analysis.

Replica-3 setup.

https://pulpito.ceph.com/yuriw-2026-07-24_19:54:08-rados-wip-yuri-testing-20260724.161317-umbrella-distro-default-trial/398134/

rados/thrash/{0-size-min-size-overrides/3-size-2-min-size 1-pg-log-overrides/short_pg_log 2-recovery-overrides/{more-async-partial-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-1} backoff/normal ceph clusters/{fixed-4} crc-failures/default d-balancer/crush-compat mon_election/connectivity msgr-failures/osd-dispatch-delay msgr/async-v1only objectstore/{bluestore/{alloc$/{stupid} base mem$/{low} onode-segment$/{1M} write$/{v1/{compr$/{yes$/{zstd}} v1}}}} rados supported-random-distro/{rocky_10} thrashers/morepggrow thrashosds-health workloads/pool-snaps-few-objects}

Test: rados/thrash/morepggrow thrashosds-health pool-snaps-few-objects
Run:  yuriw-2026-07-24_19:54:08-rados-wip-yuri-testing-20260724.161317-umbrella-distro-default-trial/398134

== Symptom ==
Test timed out after ~810 seconds with a client read op permanently stuck
"queued for pg" on a replicated pool_snaps pool.

  slow request osd_op(client.4671.0:9855 3.30b 3.fd76bf0b (undecoded)
    ondisk+retry+read+rwordered+known_if_redirected+supports_pool_eio e10455)
  initiated 2026-07-25T12:57:33.502781+0000
  currently queued for pg

Health at teardown:
  SLOW_OPS: 4 slow ops, oldest blocked 912 sec, daemons [osd.0,osd.4,osd.6]
  PG_AVAILABILITY: 541 pgs inactive

== Root Cause ==
1. morepggrow thrasher was producing ~1-2 osdmap epochs/sec, continuously
   remapping PGs and triggering peering resets.

2. At epoch 10454, PG 3.30b underwent a primary failover:
   acting [14,0,13] -> [0,14,13]  (osd.14 -> osd.0 became primary)

3. Immediately after (epoch 10455), client.4671 sent a read op to osd.0
   which was enqueued to the op_wq while PG was in Started/Primary/Peering/GetInfo.

4. osd_debug_inject_dispatch_delay (prob=0.1, dur=0.1s) combined with
   the rapid osdmap churn caused peering to be repeatedly interrupted
   before GetInfo->GetMissing->Activate could complete. Each new osdmap
   bumped lpr (last_peering_reset) causing prior peering messages to be
   discarded as stale.

5. PG eventually activated at a much later epoch (~10479) but the op
   remained blocked - never dispatched. trimq was non-empty at activation
   (pool_snaps snap trim pending) which may have contributed to the
   op not being kicked when the PG became active.

6. ceph_manager detected "no progress" continuously and ran until SIGTERM.

== Key log signatures to search for ==
  "currently queued for pg"
  "no progress seen, keeping timeout for now"
  "should_restart_peering, transitioning to Reset"
  "old_peering_msg reply_epoch ... discard"
  PG state: active mbc={} trimq=[...] (active but non-empty trim queue)

== Configuration relevant to trigger ==
  osd op queue: debug_random
  osd debug inject dispatch delay duration: 0.1
  osd debug inject dispatch delay probability: 0.1
  osd_max_pg_log_entries: 2  (aggressive log trim)
  osd_async_recovery_min_cost: 1
  thrashers/morepggrow  (continuous pg_num growth ~1-2 osdmaps/sec)
  workloads/pool-snaps-few-objects  (pool_snaps mode, ~246 objects, 194 clones)

== Pool ==
  unique_pool_0: replicated size 3 min_size 2, snap_mode=pool_snaps
  flags: hashpspool,pool_snaps,split_reads,supports_omap

== Not caused by ==
  None of the 7 PRs in QA run #78660 touch the classic OSD peering,
  op dispatch or PG activation path. Not a regression from this run.

== Possible bug ==
  Op enqueued during peering (epoch E) not re-dispatched when PG
  activates at epoch E+N after multiple peering resets, particularly
  when trimq is non-empty at activation time.
  Candidate code path: PrimaryActive on_activate_complete() / op wake-up.

2026-07-25T07:17:55.824 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:55.827 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:55.832 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.672 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.676 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.679 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.681 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.684 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.686 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:17:56.689 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.237 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.239 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.242 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.244 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.246 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.249 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.251 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.253 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:01.255 INFO:teuthology.orchestra.run.trial139.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:10.419 INFO:teuthology.orchestra.run.trial066.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:17.960 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:17.962 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:17.964 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:17.966 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:17.968 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:37.971 INFO:teuthology.orchestra.run.trial066.stdout:                "flag_point": "queued for pg",
2026-07-25T07:18:40.994 INFO:teuthology.orchestra.run.trial164.stdout:                "flag_point": "queued for pg",

2026-07-25T13:11:04.428 INFO:teuthology.orchestra.run.trial043.stdout:{
2026-07-25T13:11:04.429 INFO:teuthology.orchestra.run.trial043.stdout:    "ops": [
2026-07-25T13:11:04.429 INFO:teuthology.orchestra.run.trial043.stdout:        {
2026-07-25T13:11:04.429 INFO:teuthology.orchestra.run.trial043.stdout:            "description": "osd_op(client.4671.0:9855 3.30b 3.fd76bf0b (undecoded) ondisk+retry+read+rwordered+known_if_redirected+supports_pool_eio e10455)",
2026-07-25T13:11:04.429 INFO:teuthology.orchestra.run.trial043.stdout:            "initiated_at": "2026-07-25T12:57:33.502781+0000",
2026-07-25T13:11:04.430 INFO:teuthology.orchestra.run.trial043.stdout:            "age": 810.92538452500003,
2026-07-25T13:11:04.430 INFO:teuthology.orchestra.run.trial043.stdout:            "duration": 810.92539563499997,
2026-07-25T13:11:04.430 INFO:teuthology.orchestra.run.trial043.stdout:            "continuous": false,
2026-07-25T13:11:04.430 INFO:teuthology.orchestra.run.trial043.stdout:            "type_data": {
2026-07-25T13:11:04.430 INFO:teuthology.orchestra.run.trial043.stdout:                "flag_point": "queued for pg",
2026-07-25T13:11:04.431 INFO:teuthology.orchestra.run.trial043.stdout:                "client_info": {
2026-07-25T13:11:04.431 INFO:teuthology.orchestra.run.trial043.stdout:                    "client": "client.4671",
2026-07-25T13:11:04.431 INFO:teuthology.orchestra.run.trial043.stdout:                    "client_addr": "v1:10.20.193.164:0/1007911433",
2026-07-25T13:11:04.431 INFO:teuthology.orchestra.run.trial043.stdout:                    "tid": 9855
2026-07-25T13:11:04.432 INFO:teuthology.orchestra.run.trial043.stdout:                },
2026-07-25T13:11:04.432 INFO:teuthology.orchestra.run.trial043.stdout:                "events": [
2026-07-25T13:11:04.432 INFO:teuthology.orchestra.run.trial043.stdout:                    {
2026-07-25T13:11:04.432 INFO:teuthology.orchestra.run.trial043.stdout:                        "event": "initiated",
2026-07-25T13:11:04.432 INFO:teuthology.orchestra.run.trial043.stdout:                        "time": "2026-07-25T12:57:33.502781+0000",
2026-07-25T13:11:04.432 INFO:teuthology.orchestra.run.trial043.stdout:                        "duration": 0
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                    },
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                    {
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                        "event": "header_read",
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                        "time": "2026-07-25T12:57:33.502781+0000",
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                        "duration": 0
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                    },
2026-07-25T13:11:04.433 INFO:teuthology.orchestra.run.trial043.stdout:                    {
2026-07-25T13:11:04.434 INFO:teuthology.orchestra.run.trial043.stdout:                        "event": "throttled",
2026-07-25T13:11:04.434 INFO:teuthology.orchestra.run.trial043.stdout:                        "time": "2026-07-25T12:57:33.502783+0000",
2026-07-25T13:11:04.434 INFO:teuthology.orchestra.run.trial043.stdout:                        "duration": 1.122e-06
2026-07-25T13:11:04.434 INFO:teuthology.orchestra.run.trial043.stdout:                    },
2026-07-25T13:11:04.434 INFO:teuthology.orchestra.run.trial043.stdout:                    {
2026-07-25T13:11:04.435 INFO:teuthology.orchestra.run.trial043.stdout:                        "event": "all_read",
2026-07-25T13:11:04.435 INFO:teuthology.orchestra.run.trial043.stdout:                        "time": "2026-07-25T12:57:33.502788+0000",
2026-07-25T13:11:04.435 INFO:teuthology.orchestra.run.trial043.stdout:                        "duration": 5.5600000000000001e-06
2026-07-25T13:11:04.435 INFO:teuthology.orchestra.run.trial043.stdout:                    },
2026-07-25T13:11:04.435 INFO:teuthology.orchestra.run.trial043.stdout:                    {
2026-07-25T13:11:04.435 INFO:teuthology.orchestra.run.trial043.stdout:                        "event": "dispatched",
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                        "time": "2026-07-25T12:57:33.502795+0000",
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                        "duration": 6.7429999999999996e-06
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                    },
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                    {
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                        "event": "queued_for_pg",
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                        "time": "2026-07-25T12:57:33.502800+0000",
2026-07-25T13:11:04.436 INFO:teuthology.orchestra.run.trial043.stdout:                        "duration": 5.4500000000000003e-06
2026-07-25T13:11:04.437 INFO:teuthology.orchestra.run.trial043.stdout:                    }
2026-07-25T13:11:04.437 INFO:teuthology.orchestra.run.trial043.stdout:                ]
026-07-25T13:11:04.437 INFO:teuthology.orchestra.run.trial043.stdout:            }
2026-07-25T13:11:04.437 INFO:teuthology.orchestra.run.trial043.stdout:        }
2026-07-25T13:11:04.437 INFO:teuthology.orchestra.run.trial043.stdout:    ],
2026-07-25T13:11:04.437 INFO:teuthology.orchestra.run.trial043.stdout:    "complaint_time": 30,
2026-07-25T13:11:04.438 INFO:teuthology.orchestra.run.trial043.stdout:    "num_blocked_ops": 1
2026-07-25T13:11:04.438 INFO:teuthology.orchestra.run.trial043.stdout:}

QA run for squid backports, unsure if related to any of these changes: https://tracker.ceph.com/issues/75080

PG num is increased from 35 to 106, OSD 2 reports slow ops (op blocked for 80 seconds). wait_for_clean then times out.

<pre>
2026-02-24T18:33:05.884 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2377: test_mon_osd_pool_set:  new_pgs=106
2026-02-24T18:33:05.884 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2378: test_mon_osd_pool_set:  ceph osd pool set pool_getset pg_num 106
2026-02-24T18:33:07.240 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2379: test_mon_osd_pool_set:  ceph osd pool set pool_getset pgp_num 106
2026-02-24T18:33:09.237 INFO:tasks.workunit.client.0.trial061.stderr:set pool 35 pgp_num to 106
2026-02-24T18:33:09.246 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2380: test_mon_osd_pool_set:  wait_for_clean
...
2026-02-24T18:35:27.314 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/../../standalone/ceph-helpers.sh:1672: wait_for_clean:  test 74 = 115
2026-02-24T18:35:27.314 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/../../standalone/ceph-helpers.sh:1673: wait_for_clean:  test 74 '!=' 74
...
2026-02-24T18:35:27.571 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/../../standalone/ceph-helpers.sh:1340: get_is_making_recovery_progress:  test null '!=' null
2026-02-24T18:35:27.572 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/../../standalone/ceph-helpers.sh:1678: wait_for_clean:  ((  13 >= 13  ))
2026-02-24T18:35:27.572 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/../../standalone/ceph-helpers.sh:1679: wait_for_clean:  ceph report
</pre>

2 health warnings:

<pre>
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:            "PG_AVAILABILITY": {
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                "summary": {
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                    "message": "Reduced data availability: 41 pgs inactive, 34 pgs peering",
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                    "count": 75
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                },
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                "detail": [
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                    {
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                        "message": "pg 35.c is stuck peering for 2m, current state peering, last acting [2,1]"
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                    },
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                    {
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                        "message": "pg 35.e is stuck peering for 2m, current state peering, last acting [1,2]"
2026-02-24T18:35:27.819 INFO:tasks.workunit.client.0.trial061.stdout:                    },
...
2026-02-24T18:35:27.824 INFO:tasks.workunit.client.0.trial061.stdout:            "SLOW_OPS": {
2026-02-24T18:35:27.824 INFO:tasks.workunit.client.0.trial061.stdout:                "severity": "HEALTH_WARN",
2026-02-24T18:35:27.824 INFO:tasks.workunit.client.0.trial061.stdout:                "summary": {
2026-02-24T18:35:27.824 INFO:tasks.workunit.client.0.trial061.stdout:                    "message": "1 slow ops, oldest one blocked for 80 sec, osd.2 has slow ops",
2026-02-24T18:35:27.824 INFO:tasks.workunit.client.0.trial061.stdout:                    "count": 1
2026-02-24T18:35:27.824 INFO:tasks.workunit.client.0.trial061.stdout:                },

</pre>

Ends in failure here:

<pre>
2026-02-24T18:35:27.866 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/../../standalone/ceph-helpers.sh:1680: wait_for_clean:  return 1
2026-02-24T18:35:27.866 INFO:tasks.workunit.client.0.trial061.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1: test_mon_osd_pool_set:  rm -fr /tmp/cephtool.fdf
2026-02-24T18:35:27.867 INFO:tasks.workunit:Stopping ['cephtool'] on client.0...
2026-02-24T18:35:27.867 DEBUG:teuthology.orchestra.run.trial061:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2026-02-24T18:35:27.881 INFO:tasks.ceph.osd.2.trial061.stderr:2026-02-24T18:35:27.880+0000 7f7d4b9ea640 -1 osd.2 590 get_health_metrics reporting 1 slow ops, oldest is osd_op(client.6136.0:23 2.1 2:88c1567c:::rbd_trash_purge_schedule:head [omap-
get-vals in=16b] snapc 0=[] ondisk+read+known_if_redirected+supports_pool_eio e577)
</pre>

Lots of (injected) message failures on OSD 2:

<pre>
2026-02-24T18:33:08.280+0000 7f7d513d5640  1 --2- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 0x55fe2e8c0680 unknown :-1 s=BANNER_CONN
ECTING pgs=69 cs=39 l=0 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0)._handle_peer_banner_payload supported=3 required=0
2026-02-24T18:33:08.281+0000 7f7d43bda640 10 osd.2 581 ms_handle_connect con 0x55fe2ec4e800
2026-02-24T18:33:08.281+0000 7f7d513d5640  1 --2- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 0x55fe2e8c0680 crc :-1 s=READY pgs=69 cs
=39 l=0 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0).ready entity=osd.1 client_cookie=3740e265ac9c5f76 server_cookie=5b8f26d5b8422060 in_seq=2443 out_seq=1842
2026-02-24T18:33:08.282+0000 7f7d513d5640  0 -- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 msgr2=0x55fe2e8c0680 crc :-1 s=STATE_CONNE
CTION_ESTABLISHED l=0)._try_send injecting socket failure
2026-02-24T18:33:08.282+0000 7f7d513d5640  1 -- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 msgr2=0x55fe2e8c0680 crc :-1 s=STATE_CONNECTION_ESTABLISHED l=0)._try_send send error: (104) Connection reset by peer
2026-02-24T18:33:08.282+0000 7f7d513d5640  1 --2- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 0x55fe2e8c0680 crc :-1 s=READY pgs=69 cs=39 l=0 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0).write_message error sending 0x55fe30ba3d40, (104) Connection reset by peer
2026-02-24T18:33:08.282+0000 7f7d513d5640  1 --2- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 0x55fe2e8c0680 crc :-1 s=READY pgs=69 cs=39 l=0 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0).write_event send msg failed
2026-02-24T18:33:08.282+0000 7f7d513d5640  1 --2- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 0x55fe2e8c0680 crc :-1 s=READY pgs=69 cs=39 l=0 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0).write_event send msg failed
2026-02-24T18:33:08.282+0000 7f7d513d5640  1 --2- [v2:10.20.193.61:6804/3809169875,v1:10.20.193.61:6805/3809169875] >> [v2:10.20.193.61:6820/1227543948,v1:10.20.193.61:6821/1227543948] conn(0x55fe2ec4e800 0x55fe2e8c0680 unknown :-1 s=READY pgs=69 cs=39 l=0 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0)._fault initiating reconnect

</pre>

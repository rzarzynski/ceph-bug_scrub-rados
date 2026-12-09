Observed on:
https://pulpito.ceph.com/akupczyk-2025-04-24_20:15:33-rados-aclamk-testing-phoebe-2025-04-24-1431-distro-default-smithi/8258167/

QA tracker:
https://tracker.ceph.com/issues/71057

Test description:
rados/thrash/{0-size-min-size-overrides/2-size-2-min-size 1-pg-log-overrides/normal_pg_log 2-recovery-overrides/{more-async-partial-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-3} backoff/normal ceph clusters/{fixed-4} crc-failures/bad_map_crc_failure d-balancer/upmap-read mon_election/connectivity msgr-failures/fastclose msgr/async-v1only objectstore/{bluestore/{alloc$/{btree} base compr$/{yes$/{zlib}} mem$/{low} onode-segment$/{1M} write$/{write_random}}} rados supported-random-distro$/{centos_latest} thrashers/careful_host thrashosds-health workloads/radosbench}

Reported error:
reached maximum tries (500) after waiting for 3000 seconds


Problem:
We sometimes get troubles from thrash tests that are related to broken logic and test expecting something to complete that is simply impossible.
This seems to not be a case here.

Many radosbench were issues and completed correctly, until one hanged.


Observation:
<pre>
2025-04-24T21:25:30.745 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:Cleaning up (deleting benchmark objects)
2025-04-24T21:29:11.695 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:Removed 87230 objects
^^^1) clearing took very long
</pre>


<pre>
2025-04-24T21:25:48.129801+0000 mgr.x (mgr.4111) 1109 : cluster [DBG] pgmap v1392: 25 pgs: 1 active+recovery_wait+degraded, 2 active+recovering+remapped, 3 active+recovering, 19 active+clean; 4.8 GiB data, 2.7 GiB used, 537 GiB / 540 GiB avail; 0 B/s wr, 704 op/s; 2564/155690 objects degraded (1.647%); 8816/155690 objects misplaced (5.663%); 15 MiB/s, 247 objects/s recovering
2025-04-24T21:25:48.130794+0000 mon.a (mon.0) 3321 : cluster [DBG] osdmap e772: 16 total, 16 up, 6 in
^^^2) recovery, and but overall ok!
^^^2) I think the recovery is the reason why removing objects took so long
</pre>

<pre>
2025-04-24T21:26:44.563018+0000 mon.a (mon.0) 3442 : cluster [INF] Health check cleared: OSDMAP_FLAGS (was: nodeep-scrub flag(s) set)
2025-04-24T21:26:44.563045+0000 mon.a (mon.0) 3443 : cluster [INF] Cluster is now healthy
^^^3) Cluster thinks it is healthy
</pre>


<pre>
2025-04-24T21:27:19.018 INFO:tasks.thrashosds.thrasher:in_osds:  [15, 7] out_osds:  [4, 8, 12, 3, 11, 0, 2, 6, 10, 14, 1, 5, 9, 13] dead_osds:  [] live_osds:  [0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15]
^^^4) We have all 16 live osds, but only 2 osds in: [15,7]
</pre>

<pre>
2025-04-24T21:29:22.032 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:Maintaining 16 concurrent writes of 65536 bytes to objects of size 65536 for up to 90 seconds or 0 objects
2025-04-24T21:29:22.032 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:Object prefix: benchmark_data_smithi163_91055
2025-04-24T21:29:22.032 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:  sec Cur ops   started  finished  avg MB/s  cur MB/s last lat(s)  avg lat(s)
2025-04-24T21:29:22.032 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:    0       0         0         0         0         0           -           0
2025-04-24T21:29:23.074 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:    1      16       119       103   6.43667    6.4375  0.00140064  0.00541853
2025-04-24T21:29:23.938 INFO:tasks.radosbench.radosbench.0.smithi163.stdout:    2      16       119       103   3.21829         0           -  0.00541853
^^^5) New radosbench started, but stopped after 103 completed ops
</pre>


<pre>
2025-04-24T23:08:51.569 INFO:tasks.radosbench.radosbench.0.smithi163.stdout: 5969      16       119       103 0.00107837         0           -  0.00541853
^^^6) This hangs completely, not even timeout 90 worked
</pre>


<pre>
[akupczyk@o08 8258167]$ zcat ./remote/smithi163/log/ceph-osd.15.log.gz |grep "bluestore.*write.*benchmark_data_smithi163_91055_object.*0x0~10000$" |wc -l
    103
[akupczyk@o08 8258167]$ zcat ./remote/smithi163/log/ceph-osd.7.log.gz |grep "bluestore.*write.*benchmark_data_smithi163_91055_object.*0x0~10000$" |wc -l
    103
^^^7) 103 bluestore writes issued to both 7 and 15


[akupczyk@o08 8258167]$ zcat ./remote/smithi163/log/ceph-osd.15.log.gz |grep "bluestore.*write.*benchmark_data_smithi163_91055_object.*=" |wc -l
    103
[akupczyk@o08 8258167]$ zcat ./remote/smithi163/log/ceph-osd.7.log.gz |grep "bluestore.*write.*benchmark_data_smithi163_91055_object.*=" |wc -l
    103
^^^8) 103 bluestore writes completed on 7 and 15
</pre>



<pre>
[akupczyk@o08 8258167]$ zcat ./remote/smithi163/log/ceph-osd.7.log.gz |grep "bluestore.*_write.* = 0$" |tail -n 10
2025-04-24T21:49:33.267+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:18660850:::osdmap.1524:0# 0x0~1ba1 = 0
2025-04-24T21:49:33.267+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:46e858f0:::pg_num_history:head# 0x0~96 = 0
2025-04-24T21:49:33.267+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:7b3f43c4:::osd_superblock:0# 0x0~25e = 0
2025-04-24T21:49:36.275+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:e8af8e65:::inc_osdmap.1525:0# 0x0~f4 = 0
2025-04-24T21:49:36.275+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:15e60850:::osdmap.1525:0# 0x0~1ba1 = 0
2025-04-24T21:49:36.275+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:46e858f0:::pg_num_history:head# 0x0~96 = 0
2025-04-24T21:49:36.275+0000 7f8a5a69d640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:7b3f43c4:::osd_superblock:0# 0x0~25e = 0
2025-04-24T21:49:37.534+0000 7f8a58699640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:1ee60850:::osdmap.1526:0# 0x0~1ba1 = 0
2025-04-24T21:49:37.534+0000 7f8a58699640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:46e858f0:::pg_num_history:head# 0x0~96 = 0
2025-04-24T21:49:37.534+0000 7f8a58699640 10 bluestore(/var/lib/ceph/osd/ceph-7) _write meta #-1:7b3f43c4:::osd_superblock:0# 0x0~25e = 0
[akupczyk@o08 8258167]$ zcat ./remote/smithi163/log/ceph-osd.15.log.gz |grep "bluestore.*_write.* = 0$" |tail -n 10
2025-04-24T21:49:33.758+0000 7f16eb480640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:18660850:::osdmap.1524:0# 0x0~1ba1 = 0
2025-04-24T21:49:33.758+0000 7f16eb480640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:46e858f0:::pg_num_history:head# 0x0~96 = 0
2025-04-24T21:49:33.758+0000 7f16eb480640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:7b3f43c4:::osd_superblock:0# 0x0~25e = 0
2025-04-24T21:49:36.277+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:e8af8e65:::inc_osdmap.1525:0# 0x0~f4 = 0
2025-04-24T21:49:36.277+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:15e60850:::osdmap.1525:0# 0x0~1ba1 = 0
2025-04-24T21:49:36.277+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:46e858f0:::pg_num_history:head# 0x0~96 = 0
2025-04-24T21:49:36.277+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:7b3f43c4:::osd_superblock:0# 0x0~25e = 0
2025-04-24T21:49:37.534+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:1ee60850:::osdmap.1526:0# 0x0~1ba1 = 0
2025-04-24T21:49:37.534+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:46e858f0:::pg_num_history:head# 0x0~96 = 0
2025-04-24T21:49:37.535+0000 7f16e947c640 10 bluestore(/var/lib/ceph/osd/ceph-15) _write meta #-1:7b3f43c4:::osd_superblock:0# 0x0~25e = 0
^^^9) BlueStore still works, deep into stalled radosbench
</pre>


<pre>
cat teuthology.log |grep "^2025-04-24T21:29:1" | grep 'stdout:{"pg_ready"' |head -n 1 | sed 's/^.*stdout://' |jq
...
      {
        "osd": 15,
...
        "kb": 94371840,
        "kb_used": 427852,
...
        "kb_avail": 93943988,
      },
      {
        "osd": 7,
...
        "kb": 94371840,
        "kb_used": 571072,
...
        "kb_avail": 93800768,
      }
^^^ 10) There is space on both 7 and 15


cat teuthology.log |grep "^2025-04-24T21:39:5" | grep 'stdout:{"pg_ready"' |head -n 1 | sed 's/^.*stdout://' |jq |grep -A 100 '"pgid": "7'
        "pgid": "7.5",
        "up": [
          15,
          7
        ],
        "acting": [
          15,
          7
        ],
^ ^ ^ 11) This is for most pgs in pool 7 (I assume its pool created for radosbench)
        "pgid": "7.0",
        "up": [
          7
        ],
        "acting": [
          7
        ],
        "pgid": "7.1",
        "up": [
          15
        ],
        "acting": [
          15
        ],
        "pgid": "7.6",
        "up": [
          7
        ],
        "acting": [
          7
        ],
^^^ 12) Except pg 7.0 7.1 and 7.6 that only refer 1 OSD
</pre>


The question:
Is it normal that we did not select both 7 and 15 for pgs in 12) ?

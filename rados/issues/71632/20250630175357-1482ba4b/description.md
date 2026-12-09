The dump_scrubs command returning empty output  while scrubbing operations are in Progress

*Reproducable steps:*

 1.Created the pools, uploaded data, and waited until all PGs reached the active+clean state.

<pre>
  [ceph: root@ceph-bharath-rd-3i6q5s-node1-installer /]# ceph -s
  cluster:
    id:     c5d4cf34-44fd-11f0-ae58-fa163ec9592b
    health: HEALTH_WARN
            1 pools have many more objects per pg than average
 
  services:
    mon: 3 daemons, quorum ceph-bharath-rd-3i6q5s-node1-installer,ceph-bharath-rd-3i6q5s-node6,ceph-bharath-rd-3i6q5s-node2 (age 43h) [leader: ceph-bharath-rd-3i6q5s-node1-installer]
    mgr: ceph-bharath-rd-3i6q5s-node1-installer.iwwqoa(active, since 44h), standbys: ceph-bharath-rd-3i6q5s-node2.xgcwdj, ceph-bharath-rd-3i6q5s-node6.izisxt
    osd: 20 osds: 20 up (since 43h), 20 in (since 43h)
 
  data:
    pools:   4 pools, 66 pgs
    objects: 241.14k objects, 236 MiB
    usage:   18 GiB used, 482 GiB / 500 GiB avail
    pgs:     66 active+clean
 
[ceph: root@ceph-bharath-rd-3i6q5s-node1-installer /]#

</pre>

2.  Before initiating the scrub operations execute the "ceph daemon osd.<id> dump_scrubs" command.

*Output from node3-*

<pre>
[ceph: root@ceph-bharath-rd-3i6q5s-node3 /]# ceph daemon osd.0 dump_scrubs
ceph daemon osd.4 dump_scrubs
ceph daemon osd.9 dump_scrubs
ceph daemon osd.13 dump_scrubs
ceph daemon osd.17 dump_scrubs
[
    {
        "pgid": "5.4",
        "sched_time": "2025-06-11T02:23:35.741490+0000",
        "orig_sched_time": "2025-06-11T02:23:35.741490+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "must-scrub",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "5.4",
        "sched_time": "2025-06-11T02:23:48.635601+0000",
        "orig_sched_time": "2025-06-11T02:23:48.635601+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    }
]
[
    {
        "pgid": "7.5",
        "sched_time": "2025-06-11T02:05:39.334412+0000",
        "orig_sched_time": "2025-06-11T02:05:39.334412+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "7.16",
        "sched_time": "2025-06-11T02:05:39.523706+0000",
        "orig_sched_time": "2025-06-11T02:05:39.523706+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "7.5",
        "sched_time": "2025-06-11T02:37:53.519891+0000",
        "orig_sched_time": "2025-06-11T02:37:53.519891+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "7.16",
        "sched_time": "2025-06-11T02:38:50.270094+0000",
        "orig_sched_time": "2025-06-11T02:38:50.270094+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    }
]
[
    {
        "pgid": "7.a",
        "sched_time": "2025-06-11T02:05:39.031451+0000",
        "orig_sched_time": "2025-06-11T02:05:39.031451+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "7.a",
        "sched_time": "2025-06-11T02:24:28.658170+0000",
        "orig_sched_time": "2025-06-11T02:24:28.658170+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    }
]
[
    {
        "pgid": "5.12",
        "sched_time": "2025-06-11T02:23:35.741119+0000",
        "orig_sched_time": "2025-06-11T02:23:35.741119+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "must-scrub",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "7.1d",
        "sched_time": "2025-06-11T02:05:38.527923+0000",
        "orig_sched_time": "2025-06-11T02:05:38.527923+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "5.12",
        "sched_time": "2025-06-11T02:07:35.695573+0000",
        "orig_sched_time": "2025-06-11T02:07:35.695573+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "7.1d",
        "sched_time": "2025-06-11T02:38:23.765314+0000",
        "orig_sched_time": "2025-06-11T02:38:23.765314+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    }
]
[
    {
        "pgid": "5.0",
        "sched_time": "2025-06-11T02:23:35.757085+0000",
        "orig_sched_time": "2025-06-11T02:23:35.757085+0000",
        "forced": false,
        "level": "shallow",
        "urgency": "must-scrub",
        "eligible": true,
        "last_issue": "ok"
    },
    {
        "pgid": "5.0",
        "sched_time": "2025-06-11T02:11:37.798179+0000",
        "orig_sched_time": "2025-06-11T02:11:37.798179+0000",
        "forced": false,
        "level": "deep",
        "urgency": "periodic-regular",
        "eligible": true,
        "last_issue": "ok"
    }
]
[ceph: root@ceph-bharath-rd-3i6q5s-node3 /]#
</pre>

3. Initiate the schedule scrub

<pre>
ceph config set osd osd_scrub_min_interval 3
ceph config set osd osd_scrub_max_interval 1800
ceph config set osd osd_deep_scrub_interval 1800
ceph config set osd osd_scrub_begin_week_day 4
ceph config set osd osd_scrub_end_week_day 4
ceph config set osd osd_scrub_begin_hour 3
ceph config set osd osd_scrub_end_hour 4
</pre>

4. After initiating the scrub operation, execute the command "ceph daemon osd.<id> dump_scrubs" to retrieve the current scrub-related details from the specified OSD.

*Error output:*

<pre>
[ceph: root@ceph-bharath-rd-3i6q5s-node3 /]# ceph daemon osd.0 dump_scrubs
ceph daemon osd.4 dump_scrubs
ceph daemon osd.9 dump_scrubs
ceph daemon osd.13 dump_scrubs
ceph daemon osd.17 dump_scrubs
[]
[]
[]
[]
[]
[ceph: root@ceph-bharath-rd-3i6q5s-node3 /]#

</pre>

I verified the scenario on a pool with a single PG. The expected details were displayed only after the scrub operations had completed.

+*CEPH Version-*+ 

<pre>
[ceph: root@ceph-bharath-rd-3i6q5s-node1-installer /]# ceph -v
ceph version 20.0.0-2118-g15636479 (156364791a288e17fa0345f59194d19ba744890a) tentacle (dev)
[ceph: root@ceph-bharath-rd-3i6q5s-node1-installer /]#
</pre>

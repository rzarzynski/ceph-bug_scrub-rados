Job 8562482 in QA run https://tracker.ceph.com/issues/73181 was killed due to timeout. OSD 1 is restarted during the test but never comes back into up state. 

<pre>
  archive_path: /home/teuthworker/archive/yuriw-2025-10-21_19:06:36-rados-wip-yuri2-testing-2025-10-21-0752-squid-distro-default-smithi/8562482
  branch: wip-yuri2-testing-2025-10-21-0752-squid
  description: rados/thrash/{0-size-min-size-overrides/3-size-2-min-size 1-pg-log-overrides/short_pg_log
    2-recovery-overrides/{more-async-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-5}
    backoff/normal ceph clusters/{fixed-2 openstack} crc-failures/default d-balancer/read
    mon_election/connectivity msgr-failures/osd-dispatch-delay msgr/async-v1only objectstore/bluestore-low-osd-mem-target
    rados supported-random-distro$/{ubuntu_latest} thrashers/mapgap thrashosds-health
    workloads/snaps-few-objects-localized}
</pre>

All OSDs up when do_thrash begins:

<pre>
2025-10-21T20:09:28.809 INFO:tasks.ceph.ceph_manager.ceph:all up!
...
2025-10-21T20:09:37.122 INFO:tasks.thrashosds.thrasher:starting do_thrash
2025-10-21T20:09:37.122 INFO:tasks.thrashosds.thrasher:in_osds:  [0, 1, 2, 3, 4, 5, 6, 7] 
</pre>

Pool is removed:

<pre>
2025-10-21T20:27:56.379 INFO:tasks.ceph.ceph_manager.ceph:removing pool_name unique_pool_0
2025-10-21T20:27:56.379 DEBUG:teuthology.orchestra.run.smithi038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool rm unique_pool_0 unique_pool_0 --yes-i-really-really-mean-it
</pre>

OSD 1 is restarted then starts spitting out errors about failing to load the OSD map:

<pre>
2025-10-21T20:30:11.187 INFO:tasks.thrashosds.thrasher:Reviving osd 1
2025-10-21T20:30:11.188 INFO:tasks.ceph.osd.1:Restarting daemon
2025-10-21T20:30:11.189 DEBUG:teuthology.orchestra.run.smithi038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage daemon-helper kill ceph-osd -f --cluster ceph -i 1
2025-10-21T20:30:11.194 INFO:tasks.ceph.osd.1:Started
2025-10-21T20:30:11.195 DEBUG:teuthology.orchestra.run.smithi038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 0 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.1.asok dump_ops_in_flight
2025-10-21T20:30:11.325 INFO:teuthology.orchestra.run.smithi038.stderr:no valid command found; 10 closest matches:
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:0
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:1
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:2
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:abort
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:assert
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:config diff
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:config diff get <var>
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:config get <var>
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:config help [<var>]
2025-10-21T20:30:11.326 INFO:teuthology.orchestra.run.smithi038.stderr:config set <var> <val>...
2025-10-21T20:30:11.327 INFO:teuthology.orchestra.run.smithi038.stderr:admin_socket: invalid command
2025-10-21T20:30:11.328 DEBUG:teuthology.orchestra.run:got remote process result: 22
...
2025-10-21T20:30:17.437 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:17.429+0000 7f07d81a48c0 -1 osd.1 968 log_to_monitors true
2025-10-21T20:30:18.358 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.353+0000 7f07c68b1640 -1 osd.1 968 failed to load OSD map for epoch 1019, got 0 bytes
2025-10-21T20:30:18.551 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.457+0000 7f07b946a640 -1 osd.1 1020 failed to load OSD map for epoch 969, got 0 bytes
2025-10-21T20:30:18.551 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.457+0000 7f07b8c69640 -1 osd.1 1020 failed to load OSD map for epoch 969, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.457+0000 7f07b8c69640 -1 osd.1 1020 failed to load OSD map for epoch 970, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.457+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 969, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 970, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 971, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 972, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 973, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 974, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 975, got 0 bytes
2025-10-21T20:30:18.552 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 976, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 977, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 978, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 979, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 980, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 981, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 982, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b6c65640 -1 osd.1 1020 failed to load OSD map for epoch 983, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b946a640 -1 osd.1 1020 failed to load OSD map for epoch 970, got 0 bytes
2025-10-21T20:30:18.553 INFO:tasks.ceph.osd.1.smithi038.stderr:2025-10-21T20:30:18.461+0000 7f07b946a640 -1 osd.1 1020 failed to load OSD map for epoch 971, got 0 bytes
</pre>

OSD 1 doesn't seem to recover, test waits for it to come up again until the job is killed.

<pre>
2025-10-21T20:30:45.203 INFO:tasks.thrashosds.thrasher:joining the do_sighup greenlet
2025-10-21T20:30:45.203 INFO:tasks.thrashosds.thrasher:joining the do_optrack_toggle greenlet
2025-10-21T20:30:45.203 INFO:tasks.thrashosds.thrasher:joining the do_dump_ops greenlet
2025-10-21T20:30:45.203 INFO:tasks.thrashosds.thrasher:joining the do_noscrub_toggle greenlet
2025-10-21T20:30:45.204 INFO:tasks.ceph.ceph_manager.ceph:waiting for all up
2025-10-21T20:30:45.204 DEBUG:teuthology.orchestra.run.smithi038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd dump --format=json
...
{"osd":1,"uuid":"6c296045-6eb0-4dd6-b4da-6a9c6a3853a7","up":0,
</pre>

OSD 1 spamming clock skew errors from 21:33 until the job dies:

<pre>
[connorfa@folio02 8562482]$ zgrep "possible clock skew, rotating keys expired way too early" remote/smithi*/log/ceph-osd.1*
2025-10-21T21:33:12.229+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:12.233335+0000)
2025-10-21T21:33:13.229+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:13.233536+0000)
2025-10-21T21:33:14.233+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:14.233792+0000)
2025-10-21T21:33:15.229+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:15.233960+0000)
2025-10-21T21:33:16.232+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:16.234175+0000)
2025-10-21T21:33:17.228+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:17.234402+0000)
2025-10-21T21:33:18.228+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:18.234592+0000)
2025-10-21T21:33:19.228+0000 7f07c58af640 -1 monclient: _check_auth_rotating possible clock skew, rotating keys expired way too early (before 2025-10-21T20:33:19.234813+0000)
...
</pre>

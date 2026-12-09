Saw this in fs:workload suite: /a/vshankar-2024-07-08_09:23:41-fs-wip-vshankar-testing-20240705.161036-debug-testing-default-smithi/7791885

Description
<pre>
fs/workload/{0-centos_9.stream begin/{0-install 1-cephadm 2-logrotate 3-modules} clusters/1a11s-mds-1c-client-3node conf/{client mds mgr mon osd} mount/kclient/{base/{mount-syntax/{v1} mount overrides/{distro/stock/{centos_9.stream k-stock} ms-die-on-skipped}} ms_mode/legacy wsync/yes} objectstore-ec/bluestore-comp omap_limit/10000 overrides/{cephsqlite-timeout frag ignorelist_health ignorelist_wrongly_marked_down osd-asserts pg_health session_timeout} ranks/multi/{balancer/random export-check n/5 replication/always} standby-replay tasks/{0-subvolume/{with-no-extra-options} 1-check-counter 2-scrub/no 3-snaps/no 4-flush/no 5-quiesce/with-quiesce 6-workunit/suites/dbench}}
</pre>

From teuthology.log
<pre>
2024-07-09T23:04:07.045 DEBUG:teuthology.orchestra.run.smithi038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 300 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-mon.a.asok --format=json config get run_dir
2024-07-09T23:04:07.076 INFO:journalctl@ceph.mon.b.smithi100.stdout:Jul 09 23:04:06 smithi100 ceph-mon[37068]: pgmap v360: 97 pgs: 97 active+clean; 652 KiB data, 359 MiB used, 1.0 TiB / 1.0 TiB avail; 6.9 KiB/s rd, 1.5 KiB/s wr, 12 op/s
2024-07-09T23:04:07.076 INFO:journalctl@ceph.mon.b.smithi100.stdout:Jul 09 23:04:06 smithi100 ceph-mon[37068]: from='client.? 172.21.15.38:0/1856223152' entity='client.admin' cmd=[{"prefix": "osd pool get", "pool": "cephfs_metadata", "var": "pg_num"}]: dispatch
2024-07-09T23:04:07.076 INFO:journalctl@ceph.mon.b.smithi100.stdout:Jul 09 23:04:06 smithi100 ceph-mon[37068]: from='client.? 172.21.15.38:0/1121714744' entity='client.admin' cmd=[{"prefix": "osd pool get", "pool": "cephfs_data", "var": "pg_num"}]: dispatch
2024-07-09T23:04:07.076 INFO:journalctl@ceph.mon.b.smithi100.stdout:Jul 09 23:04:06 smithi100 ceph-mon[37068]: from='client.? 172.21.15.38:0/3032543491' entity='client.admin' cmd=[{"prefix": "fs dump", "format": "json"}]: dispatch
2024-07-09T23:04:07.082 INFO:journalctl@ceph.mon.c.smithi174.stdout:Jul 09 23:04:06 smithi174 ceph-mon[37107]: pgmap v360: 97 pgs: 97 active+clean; 652 KiB data, 359 MiB used, 1.0 TiB / 1.0 TiB avail; 6.9 KiB/s rd, 1.5 KiB/s wr, 12 op/s
2024-07-09T23:04:07.083 INFO:journalctl@ceph.mon.c.smithi174.stdout:Jul 09 23:04:06 smithi174 ceph-mon[37107]: from='client.? 172.21.15.38:0/1856223152' entity='client.admin' cmd=[{"prefix": "osd pool get", "pool": "cephfs_metadata", "var": "pg_num"}]: dispatch
2024-07-09T23:04:07.083 INFO:journalctl@ceph.mon.c.smithi174.stdout:Jul 09 23:04:06 smithi174 ceph-mon[37107]: from='client.? 172.21.15.38:0/1121714744' entity='client.admin' cmd=[{"prefix": "osd pool get", "pool": "cephfs_data", "var": "pg_num"}]: dispatch
2024-07-09T23:04:07.083 INFO:journalctl@ceph.mon.c.smithi174.stdout:Jul 09 23:04:06 smithi174 ceph-mon[37107]: from='client.? 172.21.15.38:0/3032543491' entity='client.admin' cmd=[{"prefix": "fs dump", "format": "json"}]: dispatch
2024-07-09T23:04:07.148 INFO:teuthology.orchestra.run.smithi038.stderr:admin_socket: exception getting command descriptions: [Errno 2] No such file or directory
2024-07-09T23:04:07.151 DEBUG:teuthology.orchestra.run:got remote process result: 22
</pre>

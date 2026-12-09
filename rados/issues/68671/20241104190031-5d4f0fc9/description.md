/a/hyelloji-2024-09-10_17:16:14-rados-wip-hemanth-testing-2024-09-10-0723-distro-default-smithi/7899959
<pre>
2024-09-11T02:20:29.831 INFO:tasks.thrashosds.thrasher:in_osds:  [0, 3, 6, 7, 1] out_osds:  [2, 4, 5] dead_osds:  [7] live_osds:  [0, 1, 2, 4, 5, 6, 3]
2024-09-11T02:20:29.831 INFO:tasks.thrashosds.thrasher:Reviving osd 7
2024-09-11T02:20:29.831 INFO:tasks.ceph.osd.7:Restarting daemon
2024-09-11T02:20:29.832 DEBUG:teuthology.orchestra.run.smithi193:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage daemon-helper kill ceph-osd -f --cluster ceph -i 7
2024-09-11T02:20:29.834 INFO:tasks.ceph.osd.7:Started
2024-09-11T02:20:29.834 DEBUG:teuthology.orchestra.run.smithi193:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 0 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.7.asok dump_ops_in_flight
2024-09-11T02:20:29.877 INFO:teuthology.orchestra.run.smithi165.stdout:ERROR: (22) Invalid argument
2024-09-11T02:20:29.878 INFO:teuthology.orchestra.run.smithi165.stdout:op_tracker tracking is not enabled now, so no ops are tracked currently, even those get stuck. Please enable "osd_enable_op_tracker", and the tracker will start to track new ops received afterwards.
2024-09-11T02:20:29.888 DEBUG:teuthology.orchestra.run.smithi165:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.1.asok dump_blocked_ops
2024-09-11T02:20:29.918 DEBUG:teuthology.orchestra.run.smithi165:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd unset nodeep-scrub
2024-09-11T02:20:29.926 INFO:tasks.ceph.osd.4.smithi193.stderr:2024-09-11T02:20:29.924+0000 7feeb9ea6640 -1 received  signal: Hangup from /usr/bin/python3 /bin/daemon-helper kill ceph-osd -f --cluster ceph -i 4  (PID: 33336) UID: 0
2024-09-11T02:20:29.940 INFO:teuthology.orchestra.run.smithi193.stderr:no valid command found; 10 closest matches:
2024-09-11T02:20:29.940 INFO:teuthology.orchestra.run.smithi193.stderr:0
2024-09-11T02:20:29.940 INFO:teuthology.orchestra.run.smithi193.stderr:1
2024-09-11T02:20:29.940 INFO:teuthology.orchestra.run.smithi193.stderr:2
2024-09-11T02:20:29.940 INFO:teuthology.orchestra.run.smithi193.stderr:abort
2024-09-11T02:20:29.940 INFO:teuthology.orchestra.run.smithi193.stderr:assert
2024-09-11T02:20:29.941 INFO:teuthology.orchestra.run.smithi193.stderr:config diff
2024-09-11T02:20:29.941 INFO:teuthology.orchestra.run.smithi193.stderr:config diff get <var>
2024-09-11T02:20:29.941 INFO:teuthology.orchestra.run.smithi193.stderr:config get <var>
2024-09-11T02:20:29.941 INFO:teuthology.orchestra.run.smithi193.stderr:config help [<var>]
2024-09-11T02:20:29.941 INFO:teuthology.orchestra.run.smithi193.stderr:config set <var> <val>...
2024-09-11T02:20:29.941 INFO:teuthology.orchestra.run.smithi193.stderr:admin_socket: invalid command
2024-09-11T02:20:29.943 DEBUG:teuthology.orchestra.run:got remote process result: 22
2024-09-11T02:20:29.943 INFO:tasks.ceph.ceph_manager.ceph:waiting on admin_socket for osd-7, ['dump_ops_in_flight']
2024-09-11T02:20:29.999 INFO:teuthology.orchestra.run.smithi165.stdout:ERROR: (22) Invalid argument
2024-09-11T02:20:29.999 INFO:teuthology.orchestra.run.smithi165.stdout:op_tracker tracking is not enabled now, so no ops are tracked currently, even those get stuck. Please enable "osd_enable_op_tracker", and the tracker will start to track new ops received afterwards.
2024-09-11T02:20:30.009 DEBUG:teuthology.orchestra.run.smithi165:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.1.asok dump_historic_ops
2024-09-11T02:20:30.053 INFO:tasks.ceph.osd.1.smithi165.stderr:2024-09-11T02:20:30.051+0000 7f432babf640 -1 received  signal: Hangup from /usr/bin/python3 /bin/daemon-helper kill ceph-osd -f --cluster ceph -i 1  (PID: 33317) UID: 0
2024-09-11T02:20:30.119 INFO:teuthology.orchestra.run.smithi165.stdout:ERROR: (22) Invalid argument
2024-09-11T02:20:30.119 INFO:teuthology.orchestra.run.smithi165.stdout:op_tracker tracking is not enabled now, so no ops are tracked currently, even those get stuck. Please enable "osd_enable_op_tracker", and the tracker will start to track new ops received afterwards.
2024-09-11T02:20:30.129 ERROR:teuthology.run_tasks:Saw exception from tasks.
</pre>

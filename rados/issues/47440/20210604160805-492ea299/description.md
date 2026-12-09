http://qa-proxy.ceph.com/teuthology/yuriw-2020-09-10_15:32:32-rados-wip-yuri2-testing-2020-09-08-1946-nautilus-distro-basic-smithi/5421004/teuthology.log

<pre>
2020-09-10T21:27:02.352 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700 10 client.29500.objecter  successfully canceled tick
2020-09-10T21:27:02.353 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700  1 -- v1:172.21.15.197:0/1343060562 mark_down 0x7ff1c401bb60 -- 0x7ff1c401a8d0
2020-09-10T21:27:02.353 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700 10 monclient: shutdown
2020-09-10T21:27:02.353 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700  1 -- v1:172.21.15.197:0/1343060562 mark_down 0x7ff1d0000a50 -- 0x7ff1d0004320
2020-09-10T21:27:02.353 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700  1 -- v1:172.21.15.197:0/1343060562 mark_down_all
2020-09-10T21:27:02.353 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700  1 -- v1:172.21.15.197:0/1343060562 shutdown complete.
2020-09-10T21:27:02.354 INFO:teuthology.orchestra.run.smithi197.stderr:2020-09-10 21:27:02.385 7ff1eb1ac700  1 librados: shutdown
2020-09-10T21:27:02.364 INFO:teuthology.misc:Shutting down mds daemons...
2020-09-10T21:27:02.365 INFO:teuthology.misc:Shutting down osd daemons...
2020-09-10T21:27:02.365 DEBUG:tasks.ceph.osd.0:waiting for process to exit
2020-09-10T21:27:02.366 INFO:teuthology.orchestra.run:waiting for 300
2020-09-10T21:27:02.379 INFO:tasks.ceph.osd.0.smithi197.stderr:2020-09-10 21:27:02.403 15863700 -1 received  signal: Terminated from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --xml=yes --xml-file=/var/log/ceph/valgrind/osd.0.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 0  (PID: 35023) UID: 0
2020-09-10T21:27:02.379 INFO:tasks.ceph.osd.0.smithi197.stderr:2020-09-10 21:27:02.404 15863700 -1 osd.0 886 *** Got signal Terminated ***
2020-09-10T21:27:08.468 INFO:tasks.ceph.osd.0:Stopped
2020-09-10T21:27:08.469 DEBUG:tasks.ceph.osd.1:waiting for process to exit
2020-09-10T21:27:08.469 INFO:teuthology.orchestra.run:waiting for 300
2020-09-10T21:27:08.500 INFO:tasks.ceph.osd.1.smithi197.stderr:2020-09-10 21:27:08.511 1505e700 -1 received  signal: Terminated from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --xml=yes --xml-file=/var/log/ceph/valgrind/osd.1.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 1  (PID: 35026) UID: 0
2020-09-10T21:27:08.501 INFO:tasks.ceph.osd.1.smithi197.stderr:2020-09-10 21:27:08.515 1505e700 -1 osd.1 890 *** Got signal Terminated ***
2020-09-10T21:27:14.570 INFO:tasks.ceph.osd.1:Stopped
2020-09-10T21:27:14.571 DEBUG:tasks.ceph.osd.2:waiting for process to exit
2020-09-10T21:27:14.572 INFO:teuthology.orchestra.run:waiting for 300
2020-09-10T21:27:14.604 INFO:tasks.ceph.osd.2.smithi197.stderr:2020-09-10 21:27:14.612 16060700 -1 received  signal: Terminated from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --xml=yes --xml-file=/var/log/ceph/valgrind/osd.2.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 2  (PID: 35033) UID: 0
2020-09-10T21:27:14.605 INFO:tasks.ceph.osd.2.smithi197.stderr:2020-09-10 21:27:14.616 16060700 -1 osd.2 893 *** Got signal Terminated ***
</pre>

valgrind termination

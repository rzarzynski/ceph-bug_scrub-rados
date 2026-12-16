<pre><code class="text">
2021-09-23T21:54:49.143 INFO:teuthology.orchestra.run.smithi018.stderr:reweighted osd.4 to 1 (10000)
2021-09-23T21:54:49.144 INFO:tasks.ceph.osd.3.smithi018.stderr:2021-09-23T21:54:48.878+0000 2d8c0700 -1 osd.3 3375 failed to load OSD map for epoch 3256, got 0 bytes/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-7703-gd9d088a6/rpm/el8/BUILD/ceph-17.0.0-7703-gd9d088a6/src/osd/OSD.cc: In function 'void OSDShard::register_and_wake_split_child(PG*)' thread 2c0bd700 time 2021-09-23T21:54:49.129665+0000
2021-09-23T21:54:49.144 INFO:tasks.ceph.osd.3.smithi018.stderr:/home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-7703-gd9d088a6/rpm/el8/BUILD/ceph-17.0.0-7703-gd9d088a6/src/osd/OSD.cc: 10825: FAILED ceph_assert(!slot->waiting_for_split.empty())
2021-09-23T21:54:49.145 DEBUG:teuthology.orchestra.run.smithi018:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd reweight 6 1
2021-09-23T21:54:49.156 INFO:teuthology.orchestra.run.smithi018.stdout:ERROR: (22) Invalid argument
2021-09-23T21:54:49.157 INFO:teuthology.orchestra.run.smithi018.stdout:op_tracker tracking is not enabled now, so no ops are tracked currently, even those get stuck. Please enable "osd_enable_op_tracker", and the tracker will start to track new ops received afterwards.
2021-09-23T21:54:49.176 DEBUG:teuthology.orchestra.run.smithi018:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 30 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.1.asok dump_blocked_ops
2021-09-23T21:54:49.257 INFO:tasks.ceph.osd.3.smithi018.stderr:
2021-09-23T21:54:49.258 INFO:tasks.ceph.osd.2.smithi018.stderr:2021-09-23T21:54:49.256+0000 ecce700 -1 received  signal: Hangup from /usr/bin/python3 /bin/daemon-helper term env OPENSSL_ia32cap=~0x1000000000000000 valgrind --trace-children=no --child-silent-after-fork=yes --soname-synonyms=somalloc=*tcmalloc* --num-callers=50 --suppressions=/home/ubuntu/cephtest/valgrind.supp --xml=yes --xml-file=/var/log/ceph/valgrind/osd.2.log --time-stamp=yes --vgdb=yes --exit-on-first-error=yes --error-exitcode=42 --tool=memcheck ceph-osd -f --cluster ceph -i 2  (PID: 293146) UID: 0
2021-09-23T21:54:49.268 INFO:tasks.ceph.osd.3.smithi018.stderr:2021-09-23T21:54:48.879+0000 330cb700 -1 osd.3 3375 failed to load OSD map for epoch 3300, got 0 bytes
</code></pre>



/a/amathuri-2021-09-23_18:41:13-rados-wip-yuri7-testing-2021-09-15-1429-distro-basic-smithi/6404545

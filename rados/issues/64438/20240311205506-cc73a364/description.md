/a/lflores-2024-02-13_05:06:48-rados-wip-yuri5-testing-2024-02-12-1152-distro-default-smithi/7557540
<pre><code class="text">
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: [ RUN      ] NeoRadosWatchNotify.WatchNotifyTimeout
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: handle_error cookie 94179584839488 err (107) Transport endpoint is not connected
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: ./src/test/neorados/watch_notify.cc:147: Failure
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Expected equality of these values:
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:   1u
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:     Which is: 1
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:   watchers.size()
2024-02-13T06:59:28.976 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:     Which is: 0
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Trying...
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: ./src/test/neorados/common_tests.h:132: Failure
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Value of: failed
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:   Actual: false
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Expected: true
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Operation did not error at all.
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Timed out.
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: ./src/test/neorados/watch_notify.cc:157: Failure
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Value of: rados().check_watch(handle)
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:   Actual: false
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Expected: true
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Flushing...
2024-02-13T06:59:28.977 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: Flushed...
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: ./src/osdc/Objecter.cc: In function 'void Objecter::tick()' thread 7efcf37fe640 time 2024-02-13T06:59:28.948712+0000
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify: ./src/osdc/Objecter.cc: 2180: FAILED ceph_assert(op->session)
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  ceph version 19.0.0-1442-g3d2b0d7b (3d2b0d7b9d303971fd78b4efe33cf2a06e3a7a4d) squid (dev)
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x121) [0x7efd0f2e8b4d]
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  2: /usr/lib/ceph/libceph-common.so.2(+0x180d01) [0x7efd0f2e8d01]
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  3: (Objecter::tick()+0xb95) [0x55a7e32cdda5]
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  4: (ceph::timer<ceph::coarse_mono_clock>::timer_thread()+0x1cf) [0x55a7e32f58ff]
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  5: /lib/x86_64-linux-gnu/libstdc++.so.6(+0xdc2b3) [0x7efd0f00e2b3]
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  6: /lib/x86_64-linux-gnu/libc.so.6(+0x94b43) [0x7efd0ec97b43]
2024-02-13T06:59:28.978 INFO:tasks.workunit.client.0.smithi121.stdout:             watch_notify:  7: /lib/x86_64-linux-gnu/libc.so.6(+0x126a00) [0x7efd0ed29a00]
2024-02-13T06:59:29.013 INFO:tasks.ceph.osd.5.smithi169.stderr:2024-02-13T06:59:29.015+0000 7fe01a578640 -1 received  signal: Hangup from /usr/bin/python3 /usr/bin/daemon-helper kill ceph-osd -f --cluster ceph -i 5  (PID: 25246) UID: 0
2024-02-13T06:59:29.022 INFO:tasks.workunit.client.0.smithi121.stderr:bash: line 1: 38101 Aborted                 (core dumped) ceph_test_neorados_watch_notify 2>&1
2024-02-13T06:59:29.022 INFO:tasks.workunit.client.0.smithi121.stderr:     38102 Done                    | tee ceph_test_neorados_watch_notify.log
2024-02-13T06:59:29.022 INFO:tasks.workunit.client.0.smithi121.stderr:     38103 Done                    | sed "s/^/             watch_notify: /"
</code></pre>

The read balancer was enabled during this job (d-balancer/read), so it's worth seeing if that's somehow related.

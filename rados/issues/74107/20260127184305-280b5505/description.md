After the test sets the "noup" flag, it intentionally marks an OSD down so the OSD will be prevented from being marked up:
<pre>
2025-12-02T20:06:29.743 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:55: TEST_mute:  ceph osd set noup
...
2025-12-02T20:06:31.875 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:58: TEST_mute:  ceph osd down 0
</pre>

Later, the test unsets the "noup" flag, which should allow the down OSD to be marked up again:
<pre>
2025-12-02T20:06:59.287 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:81: TEST_mute:  ceph osd unset noup
2025-12-02T20:06:59.961 INFO:tasks.workunit.client.0.smithi191.stderr:noup is unset
</pre>

The test sleeps for 5 seconds...
<pre>
2025-12-02T20:06:59.973 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:82: TEST_mute:  sleep 5
</pre>

...then resets the "noup" flag to stop OSDs from being marked up.
<pre>
2025-12-02T20:07:06.210 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:85: TEST_mute:  ceph osd set noup
</pre>

The test then looks for "HEALTH_OK" since it expected the OSD_DOWN warning to clear within the 5 second window where OSDs could be marked up. However, the OSD is still down in the health warning, and the test fails:
<pre>
2025-12-02T20:07:06.930 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:86: TEST_mute:  ceph -s
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:  cluster:
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:    id:     cb988f23-a4f0-461c-ab5e-c975bedc25f5
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:    health: HEALTH_WARN
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:            1 osds down
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:            (muted: OSDMAP_FLAGS)
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:  services:
2025-12-02T20:07:07.570 INFO:tasks.workunit.client.0.smithi191.stdout:    mon: 1 daemons, quorum a (age 2m) [leader: a]
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:    mgr: x(active, since 2m)
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:    osd: 3 osds: 2 up (since 35s), 3 in (since 81s)
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:         flags noup
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:  data:
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:    pools:   1 pools, 8 pgs
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:    objects: 0 objects, 0 B
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:    usage:   79 MiB used, 300 GiB / 300 GiB avail
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:    pgs:     8 active+undersized
2025-12-02T20:07:07.571 INFO:tasks.workunit.client.0.smithi191.stdout:
2025-12-02T20:07:07.582 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:87: TEST_mute:  ceph health
2025-12-02T20:07:07.582 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:87: TEST_mute:  grep HEALTH_OK
2025-12-02T20:07:08.168 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:87: TEST_mute:  return 1
2025-12-02T20:07:08.168 INFO:tasks.workunit.client.0.smithi191.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/health-mute.sh:17: run:  return 1
</pre>

I think we need to allow more time for the down OSD to be marked up during the 5 second sleep. We could do this by increasing the sleep from 5 seconds to 10 or 15 seconds.

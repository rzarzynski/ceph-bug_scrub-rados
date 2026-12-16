/a/jayaprakash-2026-12-13_20:47:22-rados-wip-jaya-bs-testing-13-12-2026-distro-default-trial/848322

<pre>
description: rados/standalone/{supported-random-distro/{rocky_10} workloads/mon}
</pre>

The @mon/availability.sh@ workunit fails because the @ceph health check@ does not return the expected @HEALTH_OK@, causing @TEST_availability_score@ to fail with exit status 1

<pre>
2026-12-13T20:54:27.233 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:52: TEST_availablity_score:  ceph
 osd pool stats
2026-12-13T20:54:27.363 INFO:tasks.workunit.client.0.trial095.stdout:pool foo id 1
2026-12-13T20:54:27.364 INFO:tasks.workunit.client.0.trial095.stdout:  nothing is going on
2026-12-13T20:54:27.364 INFO:tasks.workunit.client.0.trial095.stdout:
2026-12-13T20:54:27.372 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:54: TEST_availablity_score:  ceph
 -s
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:  cluster:
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:    id:     6642aa3b-7d51-44fc-a204-5f38f4b9e3a2
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:    health: HEALTH_WARN
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:            3 mgr modules have failed dependencies
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:  services:
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:    mon: 1 daemons, quorum a (age 10s) [leader: a]
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:    mgr: x(active, since 9s)
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:    osd: 3 osds: 3 up (since 3s), 3 in (since 5s)
2026-12-13T20:54:27.524 INFO:tasks.workunit.client.0.trial095.stdout:
2026-12-13T20:54:27.525 INFO:tasks.workunit.client.0.trial095.stdout:  data:
2026-12-13T20:54:27.525 INFO:tasks.workunit.client.0.trial095.stdout:    pools:   1 pools, 64 pgs
2026-12-13T20:54:27.525 INFO:tasks.workunit.client.0.trial095.stdout:    objects: 0 objects, 0 B
2026-12-13T20:54:27.525 INFO:tasks.workunit.client.0.trial095.stdout:    usage:   79 MiB used, 300 GiB / 300 GiB avail
2026-12-13T20:54:27.525 INFO:tasks.workunit.client.0.trial095.stdout:    pgs:     64 active+clean
2026-12-13T20:54:27.525 INFO:tasks.workunit.client.0.trial095.stdout:
2026-12-13T20:54:27.533 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:55: TEST_availablity_score:  ceph
 health
2026-12-13T20:54:27.533 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:55: TEST_availablity_score:  grep
 HEALTH_OK
2026-12-13T20:54:27.700 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:55: TEST_availablity_score:  retu
rn 1
2026-12-13T20:54:27.700 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/availability.sh:32: run:  return 1
</pre>

<pre>
2026-12-13T20:54:27.700 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2865: main:  teardown td/availability
...
2026-12-13T20:54:27.701 INFO:tasks.workunit.client.0.trial095.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:357: kill_daemons:  shopt -q -o xtra
ce
2026-12-13T20:54:27.701 INFO:tasks.workunit.client.0.trial095.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:357: kill_daemons:  echo true
2026-12-13T20:54:27.701 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:357: kill_daemons:  local trace=true
2026-12-13T20:54:27.701 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:358: kill_daemons:  true
2026-12-13T20:54:27.701 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:358: kill_daemons:  shopt -u -o xtrac
e
2026-12-13T20:54:27.806 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:374: kill_daemons:  return 0
...
2026-12-13T20:54:27.817 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:219: teardown:  return 0
2026-12-13T20:54:27.818 INFO:tasks.workunit.client.0.trial095.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2866: main:  return 1
2026-12-13T20:54:27.818 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-12-13T20:54:27.819 INFO:tasks.workunit:Stopping ['mon'] on client.0...
2026-12-13T20:54:27.819 DEBUG:teuthology.orchestra.run.trial095:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2026-12-13T20:54:28.124 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
</pre>

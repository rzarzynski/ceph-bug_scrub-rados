/a/skanta-2026-04-13_14:09:46-rados-wip-bharath11-testing-2026-04-13-1517-distro-default-trial/148457
/a/skanta-2026-04-13_22:41:15-rados-wip-bharath11-testing-2026-04-13-1517-distro-default-trial/149567

Rados is called with 4000 ops, however it may not manage to finish all these ops during the time for the test resulting in a test failure.
Some ops within this test appeared to be taking over 50 minutes to complete, or longer for ops that were running at the time of test failure.

<pre>
2026-04-13T19:35:59.978 INFO:tasks.rados.rados.0.trial192.stdout:2617: copy_from oid 42 from oid 47 current snap is 308
2026-04-13T19:36:24.004 INFO:tasks.rados.rados.0.trial192.stdout:2617:  finishing copy_from racing read to trial19228407-42
...
2026-04-13T20:28:01.343 INFO:tasks.rados.rados.0.trial192.stdout:2617:  finishing copy_from to trial19228407-42
2026-04-13T20:28:01.343 INFO:tasks.rados.rados.0.trial192.stdout:2617: done (2 left)
</pre>

<pre>
2026-04-13T14:53:08.024 DEBUG:teuthology.orchestra.run.trial192:> CEPH_CLIENT_ID=0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage daemon-helper kill ceph_test_rados --pool-snaps --max-ops 4000 --objects 50 --max-in-flight 16 --size 4000000 --min-stride-size 400000 --max-stride-size 800000 --max-seconds 0 --op read 100 --op write 50 --op delete 50 --op snap_create 50 --op snap_remove 50 --op rollback 50 --op copy_from 50 --op write_excl 50 --pool unique_pool_0
2026-04-13T14:53:08.064 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight read -> 100
2026-04-13T14:53:08.064 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight write -> 50
2026-04-13T14:53:08.064 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight delete -> 50
2026-04-13T14:53:08.064 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight snap_create -> 50
2026-04-13T14:53:08.064 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight snap_remove -> 50
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight rollback -> 50
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight copy_from -> 50
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:adding op weight write_excl -> 50
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:ceph version 21.0.0-436-gbc4b6428 (bc4b64280cad0d01e4955fb02be0434bd028b214) umbrella (dev - RelWithDebInfo)
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:Configuration:
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:	Number of operations: 4000
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:	Number of objects: 50
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:	Max in flight operations: 16
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:	Object size (in bytes): 4000000
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:	Write stride min: 400000
2026-04-13T14:53:08.065 INFO:tasks.rados.rados.0.trial192.stdout:	Write stride max: 800000
2026-04-13T14:53:09.012 INFO:tasks.rados.rados.0.trial192.stdout:1: write initial oid 1
2026-04-13T14:53:09.012 INFO:tasks.rados.rados.0.trial192.stdout:1:  seq_num 0 ranges {416807=475249,1542129=474678}
2026-04-13T14:53:09.016 INFO:tasks.rados.rados.0.trial192.stdout:1:  writing trial19228407-1 from 416807 to 892056 tid 1
2026-04-13T14:53:09.021 INFO:tasks.rados.rados.0.trial192.stdout:1:  writing trial19228407-1 from 1542129 to 2016807 tid 2
</pre>
...
<pre>
2026-04-13T20:17:27.351 INFO:tasks.rados.rados.0.trial192.stdout: waiting on 3
2026-04-13T20:28:01.343 INFO:tasks.rados.rados.0.trial192.stdout:2617:  finishing copy_from to trial19228407-42
2026-04-13T20:28:01.343 INFO:tasks.rados.rados.0.trial192.stdout:update_object_version oid 42 v 548 (ObjNum 850 snap 284 seq_num 850) dirty exists
2026-04-13T20:28:01.343 INFO:tasks.rados.rados.0.trial192.stdout:2617: done (2 left)
2026-04-13T20:28:01.343 INFO:tasks.rados.rados.0.trial192.stdout: waiting on 2
</pre>

Pulpito reports: <pre>hit max job timeout</pre>

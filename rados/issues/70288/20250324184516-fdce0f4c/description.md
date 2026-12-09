/a/akupczyk-2025-02-20_15:14:45-rados-aclamk-testing-ganymede-2025-02-20-0826-distro-default-smithi/8143804
/a/jayaprakash-2025-03-03_14:23:08-rados:singleton-main-distro-default-smithi/8166067

description: rados/singleton/{all/deduptool mon_election/classic msgr-failures/many msgr/async-v2only objectstore/{bluestore-options/write$/{write_v1} bluestore/bluestore-comp-zstd} rados supported-random-distro$/{ubuntu_latest}}

I am not sure what is happening here, but I observe :

<pre>
2025-02-25T12:35:15.990+0000 7efeb984d640 20 bluestore(/var/lib/ceph/osd/ceph-1) statfs store_statfs(0x167e536000/0x0/0x1680000000, data 0x2963a/0x75000, compress 0x0/0x0/0x0, omap 0x71a2, meta 0x1a48e5e)
2025-02-25T12:35:15.990+0000 7efeb984d640 20 osd.1 osd-scrub:scrub_random_backoff: lost coin flip, randomly backing off (ratio: 0.660)
2025-02-25T12:35:15.990+0000 7efeb984d640 15 osd.1 osd-scrub:restrictions_on_scrubbing: Lost in dice. Only high priority scrubs allowed.
2025-02-25T12:35:15.990+0000 7efeb984d640 10 osd.1 osd-scrub:initiate_scrub: scrub scheduling (@tick) starts. time now:2025-02-25T12:35:15.994, recovery is active?:false restrictions:<.backoff....>
2025-02-25T12:35:15.990+0000 7efeb984d640 20 osd.1 osd-scrub:initiate_scrub: no PGs are ready for scrubbing
2025-02-25T12:35:15.990+0000 7efeb984d640 10 osd.1 55 promote_throttle_recalibrate 0 attempts, promoted 0 objects and 0 B; target 25 obj/sec or 5 MiB/sec
2025-02-25T12:35:15.990+0000 7efeb984d640 20 osd.1 55 promote_throttle_recalibrate  new_prob 1000
2025-02-25T12:35:15.990+0000 7efeb984d640 10 osd.1 55 promote_throttle_recalibrate  actual 0, actual/prob ratio 1, adjusted new_prob 1000, prob 1000 -> 1000
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=7 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) in
itiated 2025-02-25T10:40:20.947833+0000 currently waiting for blocked object
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=8 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) in
itiated 2025-02-25T10:55:11.643991+0000 currently waiting for blocked object
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=9 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) in
itiated 2025-02-25T11:10:11.649199+0000 currently waiting for blocked object
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=10 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) initiated 2025-02-25T11:25:11.648404+0000 currently waiting for blocked object
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=11 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) initiated 2025-02-25T11:40:11.651783+0000 currently waiting for blocked object
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=12 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) initiated 2025-02-25T11:55:11.654785+0000 currently waiting for blocked object
2025-02-25T12:35:15.994+0000 7efeb984d640 20 slow request osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] RETRY=13 ondisk+retry+write+known_if_redirected+full_force+supports_pool_eio e55) initiated 2025-02-25T12:02:39.803988+0000 currently waiting for blocked object
</pre>

<pre>
2025-02-25T12:35:15.994+0000 7efeb984d640 -1 osd.1 55 get_health_metrics reporting 16 slow ops, oldest is osd_op(client.4659.0:1 2.3 2:d21c67f7:::bar:head [delete] snapc 0=[] ondisk+write+known_if_redirected+full_force+supports_pool_eio e55)
2025-02-25T12:35:15.994+0000 7efeb984d640 20 16 slow requests (by type [ 'delayed' : 16 ] most affected pool [ 'dedup_pool' : 16 ])
2025-02-25T12:35:15.994+0000 7efeb984d640  0 log_channel(cluster) log [WRN] : 16 slow requests (by type [ 'delayed' : 16 ] most affected pool [ 'dedup_pool' : 16 ])
</pre>

Later in the Trace :

<pre>
2025-02-25T12:35:12.978 INFO:tasks.ceph.osd.1.smithi191.stderr:2025-02-25T12:35:12.974+0000 7efeb984d640 -1 osd.1 55 get_health_metrics reporting 16 slow ops, oldest is osd_op(client.4659.0:1 2.3 2:d21c67f7:::b
ar:head [delete] snapc 0=[] ondisk+write+known_if_redirected+full_force+supports_pool_eio e55)
2025-02-25T12:35:14.028 INFO:tasks.ceph.osd.1.smithi191.stderr:2025-02-25T12:35:14.026+0000 7efeb984d640 -1 osd.1 55 get_health_metrics reporting 16 slow ops, oldest is osd_op(client.4659.0:1 2.3 2:d21c67f7:::b
ar:head [delete] snapc 0=[] ondisk+write+known_if_redirected+full_force+supports_pool_eio e55)
2025-02-25T12:35:14.892 DEBUG:teuthology.orchestra.run:got remote process result: 124
2025-02-25T12:35:14.894 INFO:tasks.workunit:Stopping ['rados/test_dedup_tool.sh'] on client.0...
2025-02-25T12:35:14.895 DEBUG:teuthology.orchestra.run.smithi191:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2025-02-25T12:35:15.025 INFO:tasks.ceph.osd.1.smithi191.stderr:2025-02-25T12:35:15.022+0000 7efeb984d640 -1 osd.1 55 get_health_metrics reporting 16 slow ops, oldest is osd_op(client.4659.0:1 2.3 2:d21c67f7:::b
ar:head [delete] snapc 0=[] ondisk+write+known_if_redirected+full_force+supports_pool_eio e55)
2025-02-25T12:35:15.187 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/run_tasks.py", line 105, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fa4cf4c16a7565f68369f71fd434146bcf0e71fa/qa/tasks/workunit.py", line 145, in task
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fa4cf4c16a7565f68369f71fd434146bcf0e71fa/qa/tasks/workunit.py", line 293, in _spawn_on_all_clients
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/parallel.py", line 84, in __exit__
    for result in self:
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/parallel.py", line 98, in __next__
    resurrect_traceback(result)
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/parallel.py", line 30, in resurrect_traceback
    raise exc.exc_info[1]
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/parallel.py", line 23, in capture_traceback
    return func(*args, **kwargs)
  File "/home/teuthworker/src/git.ceph.com_ceph-c_fa4cf4c16a7565f68369f71fd434146bcf0e71fa/qa/tasks/workunit.py", line 434, in _run_tests
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/orchestra/remote.py", line 535, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_62c9c10d016062770a485497e7c89c51ddaa29e6/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed (workunit test rados/test_dedup_tool.sh) on smithi191 with status 124: 'mkdir -p -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=fa4cf4c16a7565f68369f71fd434146bcf0e71fa TESTDIR="/home/ubuntu/cephtest" CEPH_ARGS="--cluster ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 CEPH_MNT=/home/ubuntu/cephtest/mnt.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/workunits/rados/test_dedup_tool.sh'

</pre>

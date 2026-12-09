/a/skanta-2026-11-21_07:05:55-rados-wip-bharath33-testing-20261121.050659-main-distro-default-trial/778375
/a/skanta-2026-11-22_04:14:32-rados-wip-bharath33-testing-20261121.050659-main-distro-default-trial/780924

Description: rados/standalone/{supported-random-distro/{ubuntu_24.04} workloads/mon-stretch}

Found in testing of https://github.com/ceph/ceph/pull/72758

<pre>
2026-11-21T14:40:23.201 INFO:tasks.workunit.client.0.trial079.stderr:Traceback (most recent call last):
2026-11-21T15:19:00.098 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon-stretch/mon-stretch-helpers.sh:134: check_objects:  cmp td/mon-stretch-upgrade-rules/got td/mon-stretch-upgrade-rules/e20
2026-11-21T15:19:00.099 INFO:tasks.workunit.client.0.trial079.stderr:cmp: EOF on td/mon-stretch-upgrade-rules/e20 after byte 4096, in line 18
2026-11-21T15:19:00.099 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon-stretch/mon-stretch-helpers.sh:134: check_objects:  return 1
2026-11-21T15:19:00.099 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon-stretch/mon-stretch-helpers.sh:309: check_pools:  return 1
2026-11-21T15:19:00.099 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon-stretch/mon-stretch-upgrade-rules.sh:162: TEST_commit_keeps_rules_of_every_kind:  return 1
2026-11-21T15:19:00.099 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon-stretch/mon-stretch-helpers.sh:21: run_stretch_tests:  return 1
2026-11-21T15:19:00.099 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2863: main:  code=1
2026-11-21T15:19:00.100 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2865: main:  teardown td/mon-stretch-upgrade-rules 1
...
2026-11-21T15:19:00.233 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:212: teardown:  '[' no = yes ']'
2026-11-21T15:19:00.234 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:219: teardown:  return 0
2026-11-21T15:19:00.234 INFO:tasks.workunit.client.0.trial079.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2866: main:  return 1
2026-11-21T15:19:00.235 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-11-21T15:19:00.237 INFO:tasks.workunit:Stopping ['mon-stretch'] on client.0...
2026-11-21T15:19:00.237 DEBUG:teuthology.orchestra.run.trial079:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2026-11-21T15:19:00.608 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/run_tasks.py", line 105, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_35a738c04f94575244de8e6454856e08450d0c65/qa/tasks/workunit.py", line 205, in task
    _spawn_on_all_clients(ctx, refspec, all_tasks, config.get('env'),
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_35a738c04f94575244de8e6454856e08450d0c65/qa/tasks/workunit.py", line 354, in _spawn_on_all_clients
    with parallel() as p:
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 84, in __exit__
    for result in self:
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 98, in __next__
    resurrect_traceback(result)
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 30, in resurrect_traceback
    raise exc.exc_info[1]
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 23, in capture_traceback
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_35a738c04f94575244de8e6454856e08450d0c65/qa/tasks/workunit.py", line 570, in _run_tests
    remote.run(
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/remote.py", line 599, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed (workunit test mon-stretch/mon-stretch-upgrade-rules.sh) on trial079 with status 1: 'cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=35a738c04f94575244de8e6454856e08450d0c65 TESTDIR="/home/ubuntu/cephtest" CEPH_CLIENT_ID=0 CEPH_ARGS="--cluster=ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 CEPH_MNT=/home/ubuntu/cephtest/mnt.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/standalone/mon-stretch/mon-stretch-upgrade-rules.sh'
</pre>

Review of the failure from Ronen on PR https://github.com/ceph/ceph/pull/72758:

What happens

1. The test creates `e2` as a legacy EC pool (`osd_pool_default_flag_ec_optimizations false`) and writes 4 KiB objects to it.
2. After `ceph osd require-osd-release vampire`, `check_pools` reads the objects back correctly.
3. The test runs `ceph osd pool set e2 allow_ec_optimizations true`, then `ceph osd pool set e2 num_zones 2`.
4. The next `rados -p e2 get e20` returns too much data:

<pre>
cmp: EOF on td/mon-stretch-upgrade-rules/e20 after byte 4096, in line 22
</pre>

     
The expected object is 4096 bytes. What came back is longer, and its first 4096 bytes are correct.

The OSD logs show that the client sent this read as an EC direct read: a `get-internal-versions` to the primary shard, and data reads to shards s1 and s4. Each shard returned 4096 bytes:

```
osd.3: osd_op(client.8350.0:2 5.1s0 5:93c20e61:::e20:head [get-internal-versions-v2 out=114b] ... ec_direct_read ...)
osd.0: osd_op(client.8350.0:3 5.1s1 5:93c20e61:::e20:head [read 0~4096 out=4096b,get-internal-versions-v2 out=114b] ... ec_direct_read ...)
osd.5: osd_op(client.8350.0:4 5.1s4 5:93c20e61:::e20:head [read 0~4096 out=4096b,get-internal-versions-v2 out=114b] ... ec_direct_read ...)
```

The object was written while `e2` was a legacy pool. With this PR, the default `rados_replica_read_policy` is `balance`, so after the pool is converted, `rados get` takes the split/direct-read path instead of reading through the primary. That path seems to read this object as if it had the optimized layout, and puts together more than the object's size. Without this PR, the read goes through the primary and the test passes.

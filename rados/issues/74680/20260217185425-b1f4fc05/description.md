/a/lflores-2026-01-26_23:21:06-rados-wip-yuri12-testing-2026-01-22-2045-distro-default-trial/19103
<pre>
2026-01-27T00:00:24.325 INFO:journalctl@ceph.osd.0.trial169.stdout:Jan 27 00:00:24 trial169 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-osd-0[113308]: 2026-01-27T00:00:24.065+0000 7fc648e92640 -1 osd.0 177 heartbeat_check: no reply from 10.20.193.183:6828 osd.7 since back 2026-01-27T00:00:23.177328+0000 front 2026-01-26T23:59:31.174077+0000 (oldest deadline 2026-01-26T23:59:54.674024+0000)
2026-01-27T00:00:24.343 DEBUG:teuthology.orchestra.run.trial169:> sudo /home/ubuntu/cephtest/cephadm --image quay.ceph.io/ceph-ci/ceph:reef shell -c /etc/ceph/ceph.conf -k /etc/ceph/ceph.client.admin.keyring --fsid 0660f2ef-fb12-11f0-849e-d404e6e7d460 -e sha1=3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768 -- bash -c 'ceph versions | jq -e '"'"'.overall | length == 1'"'"''
2026-01-27T00:00:24.526 INFO:teuthology.orchestra.run.trial169.stderr:Inferring config /var/lib/ceph/0660f2ef-fb12-11f0-849e-d404e6e7d460/mon.a/config
2026-01-27T00:00:24.537 INFO:journalctl@ceph.mgr.x.trial183.stdout:Jan 27 00:00:24 trial183 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-mgr-x[81211]: ::ffff:10.20.193.183 - - [27/Jan/2026:00:00:24] "GET /metrics HTTP/1.1" 200 - "" "Prometheus/3.6.0"
2026-01-27T00:00:24.579 INFO:journalctl@ceph.osd.3.trial169.stdout:Jan 27 00:00:24 trial169 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-osd-3[61295]: 2026-01-27T00:00:24.356+0000 7f3b6afe7640 -1 osd.3 177 heartbeat_check: no reply from 10.20.193.183:6804 osd.4 ever on either front or back, first ping sent 2026-01-27T00:00:01.838820+0000 (oldest deadline 2026-01-27T00:00:21.838820+0000)
2026-01-27T00:00:24.579 INFO:journalctl@ceph.osd.3.trial169.stdout:Jan 27 00:00:24 trial169 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-osd-3[61295]: 2026-01-27T00:00:24.356+0000 7f3b6afe7640 -1 osd.3 177 heartbeat_check: no reply from 10.20.193.183:6812 osd.5 since back 2026-01-27T00:00:22.740868+0000 front 2026-01-26T23:59:31.536912+0000 (oldest deadline 2026-01-26T23:59:56.836886+0000)
2026-01-27T00:00:24.904 INFO:journalctl@ceph.osd.6.trial183.stdout:Jan 27 00:00:24 trial183 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-osd-6[44748]: 2026-01-27T00:00:24.547+0000 7fbd3e209640 -1 osd.6 177 get_health_metrics reporting 1 slow ops, oldest is osd_op(osd.2.16:24 5.2s0 5:4292ac85:::trial16990314-23:head [assert-version v228,copy-get max 8388608 in=29b] snapc 0=[] ondisk+read+known_if_redirected+supports_pool_eio e159)
2026-01-27T00:00:25.024 INFO:teuthology.orchestra.run.trial169.stdout:false
2026-01-27T00:00:25.136 INFO:journalctl@ceph.osd.0.trial169.stdout:Jan 27 00:00:25 trial169 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-osd-0[113308]: 2026-01-27T00:00:25.041+0000 7fc648e92640 -1 osd.0 177 heartbeat_check: no reply from 10.20.193.183:6828 osd.7 since back 2026-01-27T00:00:23.177328+0000 front 2026-01-26T23:59:31.174077+0000 (oldest deadline 2026-01-26T23:59:54.674024+0000)
2026-01-27T00:00:25.136 INFO:journalctl@ceph.mon.a.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[103781]: from='client.34269 -' entity='client.admin' cmd=[{"prefix": "orch ps", "target": ["mon-mgr", ""]}]: dispatch
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.a.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[103781]: 1 slow requests (by type [ 'started' : 1 ] most affected pool [ 'unique_pool_0' : 1 ])
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.a.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[103781]: from='client.? 10.20.193.169:0/1559867760' entity='client.admin' cmd={"prefix": "versions"} : dispatch
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.a.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[103781]: osd.4 reported failed by osd.3
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.c.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[106256]: from='client.34269 -' entity='client.admin' cmd=[{"prefix": "orch ps", "target": ["mon-mgr", ""]}]: dispatch
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.c.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[106256]: 1 slow requests (by type [ 'started' : 1 ] most affected pool [ 'unique_pool_0' : 1 ])
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.c.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[106256]: from='client.? 10.20.193.169:0/1559867760' entity='client.admin' cmd={"prefix": "versions"} : dispatch
2026-01-27T00:00:25.137 INFO:journalctl@ceph.mon.c.trial169.stdout:Jan 27 00:00:24 trial169 ceph-mon[106256]: osd.4 reported failed by osd.3
2026-01-27T00:00:25.154 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-01-27T00:00:25.155 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/run_tasks.py", line 105, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/task/parallel.py", line 48, in task
    with parallel.parallel() as p:
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/parallel.py", line 84, in __exit__
    for result in self:
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/parallel.py", line 98, in __next__
    resurrect_traceback(result)
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/parallel.py", line 30, in resurrect_traceback
    raise exc.exc_info[1]
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/parallel.py", line 23, in capture_traceback
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/task/parallel.py", line 64, in _run_spawned
    mgr = run_tasks.run_one_task(taskname, ctx=ctx, config=config)
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/task/sequential.py", line 47, in task
    mgr = run_tasks.run_one_task(taskname, ctx=ctx, config=confg)
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_ceph-c_3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768/qa/tasks/cephadm.py", line 1467, in shell
    _shell(
  File "/home/teuthworker/src/git.ceph.com_ceph-c_3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768/qa/tasks/cephadm.py", line 41, in _shell
    return remote.run(
           ^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/orchestra/remote.py", line 575, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_c433f1062990a0488dc29a553589bc609a460691/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed on trial169 with status 1: 'sudo /home/ubuntu/cephtest/cephadm --image quay.ceph.io/ceph-ci/ceph:reef shell -c /etc/ceph/ceph.conf -k /etc/ceph/ceph.client.admin.keyring --fsid 0660f2ef-fb12-11f0-849e-d404e6e7d460 -e sha1=3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768 -- bash -c \'ceph versions | jq -e \'"\'"\'.overall | length == 1\'"\'"\'\''
</pre>


The cephadm check confirms that "overall" is "length of 1", which is true when the upgrade is complete. However, at the time that it checks, the "overall" length is 2, indicating that the upgrade is still in the middle. We can see that the OSDs and the MDS daemons have yet to finish upgrading:
<pre>
2026-01-27T00:00:24.207 INFO:teuthology.orchestra.run.trial169.stdout:{
2026-01-27T00:00:24.207 INFO:teuthology.orchestra.run.trial169.stdout:    "mon": {
2026-01-27T00:00:24.207 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 20.3.0-4917-g3d6b1b3d (3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768) tentacle (dev - RelWithDebInfo)": 3
2026-01-27T00:00:24.207 INFO:teuthology.orchestra.run.trial169.stdout:    },
2026-01-27T00:00:24.207 INFO:teuthology.orchestra.run.trial169.stdout:    "mgr": {
2026-01-27T00:00:24.207 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 20.3.0-4917-g3d6b1b3d (3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768) tentacle (dev - RelWithDebInfo)": 2
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    },
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    "osd": {
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 18.2.7-1045-g33b53177 (33b5317784c2da659b7d6bbefa74cc14498a7295) reef (stable)": 6,
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 20.3.0-4917-g3d6b1b3d (3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768) tentacle (dev - RelWithDebInfo)": 2
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    },
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    "mds": {
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 18.2.7-1045-g33b53177 (33b5317784c2da659b7d6bbefa74cc14498a7295) reef (stable)": 2
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    },
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    "overall": {
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 18.2.7-1045-g33b53177 (33b5317784c2da659b7d6bbefa74cc14498a7295) reef (stable)": 8,
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:        "ceph version 20.3.0-4917-g3d6b1b3d (3d6b1b3d386baba85d9a158a9bc5b6bcb2cd1768) tentacle (dev - RelWithDebInfo)": 7
2026-01-27T00:00:24.208 INFO:teuthology.orchestra.run.trial169.stdout:    }
2026-01-27T00:00:24.209 INFO:teuthology.orchestra.run.trial169.stdout:}
</pre>

There is evidence of slow ops on the OSDs right before the traceback:
<pre>
2026-01-27T00:00:24.904 INFO:journalctl@ceph.osd.6.trial183.stdout:Jan 27 00:00:24 trial183 ceph-0660f2ef-fb12-11f0-849e-d404e6e7d460-osd-6[44748]: 2026-01-27T00:00:24.547+0000 7fbd3e209640 -1 osd.6 177 get_health_metrics reporting 1 slow ops, oldest is osd_op(osd.2.16:24 5.2s0 5:4292ac85:::trial16990314-23:head [assert-version v228,copy-get max 8388608 in=29b] snapc 0=[] ondisk+read+known_if_redirected+supports_pool_eio e159)
</pre>

So, there is either a blocked op, or perhaps the system was just slow. At this time, this error is nondeterministic. The same test passed except for an expected IOPS warning in a rerun:
/a/yuriw-2026-01-22_22:40:58-rados-wip-yuri12-testing-2026-01-22-2045-distro-default-trial/13158

/a/skanta-2025-07-26_06:22:18-rados-wip-bharath9-testing-2025-07-26-0628-distro-default-smithi/8407536
<pre>
2025-07-26T09:09:34.349 INFO:tasks.thrashosds.thrasher:No pgs; trying again
2025-07-26T09:09:34.351 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1502, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1047, in test_pool_min_size
    acting_set = self.get_rand_pg_acting_set(pool_id)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 954, in get_rand_pg_acting_set
    while proceed():
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/contextutil.py", line 134, in __call__
    raise MaxWhileTries(error_msg)
teuthology.exceptions.MaxWhileTries: 'get_pg_stats' reached maximum tries (3) after waiting for 15 seconds

2025-07-26T09:09:34.351 ERROR:tasks.thrashosds.thrasher:exception:
Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1373, in do_thrash
    self._do_thrash()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1502, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1047, in test_pool_min_size
    acting_set = self.get_rand_pg_acting_set(pool_id)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 954, in get_rand_pg_acting_set
    while proceed():
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/contextutil.py", line 134, in __call__
    raise MaxWhileTries(error_msg)
teuthology.exceptions.MaxWhileTries: 'get_pg_stats' reached maximum tries (3) after waiting for 15 seconds
...
2025-07-26T09:09:41.301 INFO:tasks.ceph.mon.b.smithi019.stderr:2025-07-26T09:09:41.277+0000 7fe57926d640 -1 mon.b@1(peon) e1 *** Got Signal Terminated ***
2025-07-26T09:09:41.491 INFO:tasks.ceph.mgr.x.smithi072.stderr:daemon-helper: command crashed with signal 15
2025-07-26T09:11:41.153 DEBUG:teuthology.orchestra.run:got remote process result: 124
2025-07-26T09:11:41.156 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/contextutil.py", line 32, in nested
    yield vars
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph.py", line 2012, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph.py", line 1324, in osd_scrub_pgs
    osd_dump = manager.get_osd_dump_json()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 2651, in get_osd_dump_json
    out = self.raw_cluster_cmd('osd', 'dump', '--format=json')
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1702, in raw_cluster_cmd
    return self.run_cluster_cmd(**kwargs).stdout.getvalue()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1693, in run_cluster_cmd
    return self.controller.run(**kwargs)
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/remote.py", line 575, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed on smithi001 with status 124: 'sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd dump --format=json'
...
raceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph.py", line 1526, in run_daemon
    yield
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/contextutil.py", line 32, in nested
    yield vars
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph.py", line 2012, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph.py", line 1324, in osd_scrub_pgs
    osd_dump = manager.get_osd_dump_json()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 2651, in get_osd_dump_json
    out = self.raw_cluster_cmd('osd', 'dump', '--format=json')
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1702, in raw_cluster_cmd
    return self.run_cluster_cmd(**kwargs).stdout.getvalue()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_f5a11d7f8fa0e8642a3bd53c2803cba1227712ad/qa/tasks/ceph_manager.py", line 1693, in run_cluster_cmd
    return self.controller.run(**kwargs)
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/remote.py", line 575, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_bb07fbf8b821d133ffd961d10a72c4813e0d7a11/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed on smithi001 with status 124: 'sudo adjust-ulimits 
</pre>

Originally found in this testing batch: https://tracker.ceph.com/issues/72299

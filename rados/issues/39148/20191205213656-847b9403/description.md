<pre>
2019-04-05T06:16:58.397 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 86, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 65, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/task/full_sequential.py", line 37, in task
    mgr.__exit__(*exc_info)
  File "/usr/lib/python2.7/contextlib.py", line 24, in __exit__
    self.gen.next()
  File "/home/teuthworker/src/github.com_ceph_ceph_luminous/qa/tasks/radosbench.py", line 132, in task
    run.wait(radosbench.itervalues(), timeout=timeout)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 453, in wait
    check_time()
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/contextutil.py", line 132, in __call__
    raise MaxWhileTries(error_msg)
MaxWhileTries: reached maximum tries (500) after waiting for 3000 seconds
</pre>

powercycle/osd/{clusters/3osd-1per-target.yaml objectstore/bluestore-stupid.yaml powercycle/default.yaml tasks/radosbench.yaml thrashosds-health.yaml whitelist_health.yaml}

/a/yuriw-2019-04-04_16:22:30-powercycle-luminous-distro-basic-smithi/3810760
/a/yuriw-2019-04-05_14:12:14-powercycle-luminous-distro-basic-smithi/3813127/

It fails to recover before timeout.

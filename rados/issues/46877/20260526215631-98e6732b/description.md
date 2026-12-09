http://sentry.ceph.com/sepia/teuthology/issues/2921/ only seen rarely so setting sev/prio accordingly

/a/yuriw-2020-08-06_00:31:28-rados-wip-yuri8-testing-octopus-distro-basic-smithi/5291067

<pre>
2020-08-06T11:01:24.064 INFO:tasks.mon_clock_skew_check.ceph_manager:quorum is size 21
2020-08-06T11:01:24.064 INFO:tasks.mon_clock_skew_check:sleeping for 30.0 seconds
2020-08-06T11:01:54.066 INFO:teuthology.orchestra.run.smithi123:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph --log-early health --format=json
2020-08-06T11:01:54.402 INFO:teuthology.orchestra.run.smithi123.stdout:
2020-08-06T11:01:54.413 INFO:teuthology.orchestra.run.smithi123.stdout:{"status":"HEALTH_OK","checks":{},"mutes":[]}
2020-08-06T11:01:54.414 INFO:tasks.mon_clock_skew_check.ceph_manager:health:

{"status":"HEALTH_OK","checks":{},"mutes":[]}
2020-08-06T11:01:54.414 INFO:tasks.mon_clock_skew_check:got health {'status': 'HEALTH_OK', 'checks': {}, 'mutes': []}
2020-08-06T11:01:54.414 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 90, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 69, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_wip-yuri8-testing-octopus/qa/tasks/mon_clock_skew_check.py", line 69, in task
    raise RuntimeError('expected MON_CLOCK_SKEW but got none')
RuntimeError: expected MON_CLOCK_SKEW but got none
2020-08-06T11:01:54.446 ERROR:teuthology.run_tasks: Sentry event: http://sentry.ceph.com/sepia/teuthology/?q=eca6b8178ae840afb988d98d6c2e3c00
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 90, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 69, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_wip-yuri8-testing-octopus/qa/tasks/mon_clock_skew_check.py", line 69, in task
    raise RuntimeError('expected MON_CLOCK_SKEW but got none')
RuntimeError: expected MON_CLOCK_SKEW but got none
</pre>

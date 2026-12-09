<pre>
2021-04-05T17:04:53.832 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_85d61eae4759f46ce21e9a37cd816a7a1a66c9d5/teuthology/run_tasks.py", line 91, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_85d61eae4759f46ce21e9a37cd816a7a1a66c9d5/teuthology/run_tasks.py", line 70, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/github.com_ideepika_ceph_fc430897399d00a6bce6b5ce19341729eefd3188/qa/tasks/scrub_test.py", line 390, in task
    test_repair_corrupted_obj(ctx, manager, pg, osd_remote, obj_path, 'rbd')
  File "/home/teuthworker/src/github.com_ideepika_ceph_fc430897399d00a6bce6b5ce19341729eefd3188/qa/tasks/scrub_test.py", line 94, in test_repair_corrupted_obj
    repair(manager, pg, pool)
  File "/home/teuthworker/src/github.com_ideepika_ceph_fc430897399d00a6bce6b5ce19341729eefd3188/qa/tasks/scrub_test.py", line 88, in repair
    assert not inconsistent
AssertionError
2021-04-05T17:04:54.213 ERROR:teuthology.run_tasks: Sentry event: https://sentry.ceph.com/organizations/ceph/?query=910a44f567234774a573c3027257e874
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_85d61eae4759f46ce21e9a37cd816a7a1a66c9d5/teuthology/run_tasks.py", line 91, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_85d61eae4759f46ce21e9a37cd816a7a1a66c9d5/teuthology/run_tasks.py", line 70, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/github.com_ideepika_ceph_fc430897399d00a6bce6b5ce19341729eefd3188/qa/tasks/scrub_test.py", line 390, in task
    test_repair_corrupted_obj(ctx, manager, pg, osd_remote, obj_path, 'rbd')
  File "/home/teuthworker/src/github.com_ideepika_ceph_fc430897399d00a6bce6b5ce19341729eefd3188/qa/tasks/scrub_test.py", line 94, in test_repair_corrupted_obj
    repair(manager, pg, pool)
  File "/home/teuthworker/src/github.com_ideepika_ceph_fc430897399d00a6bce6b5ce19341729eefd3188/qa/tasks/scrub_test.py", line 88, in repair
    assert not inconsistent
AssertionError
</pre>

/a/ideepika-2021-04-05_14:32:13-rados-wip-deepika-testing-2021-04-05-0643-distro-basic-smithi/6022340
/a/sage-2021-04-06_20:05:38-rados-wip-sage-testing-2021-04-06-1403-distro-basic-smithi/6025317

https://sentry.ceph.com/organizations/ceph/issues/6725/events/910a44f567234774a573c3027257e874/events/?project=2

/a/yuriw-2020-07-13_23:00:15-rados-wip-yuri8-testing-2020-07-13-1946-octopus-distro-basic-smithi/5223971

<pre>
2020-07-14T11:46:41.479 INFO:tasks.thrashosds.thrasher:not all PGs are active or peered
2020-07-14T11:46:41.480 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_wip-yuri8-testing-2020-07-13-1946-octopus/qa/tasks/ceph_manager.py", line 122, in wrapper
    return func(self)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_wip-yuri8-testing-2020-07-13-1946-octopus/qa/tasks/ceph_manager.py", line 1208, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_wip-yuri8-testing-2020-07-13-1946-octopus/qa/tasks/ceph_manager.py", line 880, in test_pool_min_size
    while proceed():
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/contextutil.py", line 133, in __call__
    raise MaxWhileTries(error_msg)
teuthology.exceptions.MaxWhileTries: 'check for active or peered' reached maximum tries (5) after waiting for 25 seconds
</pre>

/a/skanta-2026-04-13_14:09:46-rados-wip-bharath11-testing-2026-04-13-1517-distro-default-trial/148640

QA Test failed with not all PGs are active or peered.

Test was given 5 tries in 125 seconds. PGs did not come back as active or peered, so it seems the watchdog barked and the test was failed.

<pre>
2026-04-13T17:42:20.594 INFO:tasks.thrashosds.thrasher:not all PGs are active or peered
2026-04-13T17:42:20.599 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 1513, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 1066, in test_pool_min_size
    while proceed():
          ^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_426ec63bc4a39bba882efb593125294667afc593/teuthology/contextutil.py", line 134, in __call__
    raise MaxWhileTries(error_msg)
teuthology.exceptions.MaxWhileTries: 'check for active or peered' reached maximum tries (5) after waiting for 125 seconds
 
2026-04-13T17:42:20.600 ERROR:tasks.thrashosds.thrasher:exception:
Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 1384, in do_thrash
    self._do_thrash()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 1513, in _do_thrash
    self.choose_action()()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_bc4b64280cad0d01e4955fb02be0434bd028b214/qa/tasks/ceph_manager.py", line 1066, in test_pool_min_size
    while proceed():
          ^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_426ec63bc4a39bba882efb593125294667afc593/teuthology/contextutil.py", line 134, in __call__
    raise MaxWhileTries(error_msg)
teuthology.exceptions.MaxWhileTries: 'check for active or peered' reached maximum tries (5) after waiting for 125 seconds
2026-04-13T17:42:25.236 INFO:tasks.daemonwatchdog.daemon_watchdog:BARK! unmounting mounts and killing all daemons
</pre>

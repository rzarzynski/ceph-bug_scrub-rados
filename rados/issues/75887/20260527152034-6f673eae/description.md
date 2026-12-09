/a/skanta-2026-04-06_10:26:47-rados-wip-bharath14-testing-2026-04-06-1412-squid-distro-default-trial/133145
<pre>
2026-04-06T12:03:34.641 INFO:tasks.cephfs_test_runner:======================================================================
2026-04-06T12:03:34.641 INFO:tasks.cephfs_test_runner:ERROR: test_disable_stretch_mode (tasks.stretch_mode_disable_enable.TestStretchMode.test_disable_stretch_mode)
2026-04-06T12:03:34.641 INFO:tasks.cephfs_test_runner:Test disabling stretch mode with the following scenario:
2026-04-06T12:03:34.641 INFO:tasks.cephfs_test_runner:----------------------------------------------------------------------
2026-04-06T12:03:34.641 INFO:tasks.cephfs_test_runner:Traceback (most recent call last):
2026-04-06T12:03:34.641 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_6a077e1213e056f45841f78a876567416f29434b/qa/tasks/stretch_mode_disable_enable.py", line 526, in test_disable_stretch_mode
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:    self.wait_until_true_and_hold(
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_6a077e1213e056f45841f78a876567416f29434b/qa/tasks/ceph_test_case.py", line 378, in wait_until_true_and_hold
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:    raise TestTimeoutError("Timed out after {0}s and {1} retries".format(elapsed, retry_count))
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:tasks.ceph_test_case.TestTimeoutError: Timed out after 60s and 0 retries
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:======================================================================
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:ERROR: test_disable_stretch_mode (tasks.stretch_mode_disable_enable.TestStretchMode.test_disable_stretch_mode)
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:Test disabling stretch mode with the following scenario:
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:----------------------------------------------------------------------
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:Traceback (most recent call last):
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_6a077e1213e056f45841f78a876567416f29434b/qa/tasks/stretch_mode_disable_enable.py", line 169, in tearDown   
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:    self.mgr_cluster.mon_manager.revive_osd(osd['osd'])
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_6a077e1213e056f45841f78a876567416f29434b/qa/tasks/ceph_manager.py", line 3154, in revive_osd
2026-04-06T12:03:34.642 INFO:tasks.cephfs_test_runner:    self.wait_run_admin_socket('osd', osd,
2026-04-06T12:03:34.643 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_6a077e1213e056f45841f78a876567416f29434b/qa/tasks/ceph_manager.py", line 2016, in wait_run_admin_socket    
2026-04-06T12:03:34.643 INFO:tasks.cephfs_test_runner:    raise Exception('timed out waiting for admin_socket '
2026-04-06T12:03:34.643 INFO:tasks.cephfs_test_runner:Exception: timed out waiting for admin_socket to appear after osd.0 restart
</pre>

http://qa-proxy.ceph.com/teuthology/yuriw-2020-09-10_22:09:32-rados-wip-yuri2-testing-2020-09-10-0000-nautilus-distro-basic-smithi/5422105/teuthology.log
<pre>
2020-09-11T09:36:02.954 INFO:tasks.ceph.osd.5.smithi096.stderr:2020-09-11 09:36:02.957 7f4dca2e4700 -1 osd.5 37 osdmap NOUP flag is set, waiting for it to clear
2020-09-11T09:36:02.955 INFO:tasks.ceph.osd.3.smithi174.stderr:2020-09-11 09:36:02.957 7f070545d700 -1 osd.3 37 osdmap NOUP flag is set, waiting for it to clear
2020-09-11T09:36:03.661 INFO:tasks.ceph.osd.5.smithi096.stderr:2020-09-11 09:36:03.665 7f4dcd2ea700 -1 osd.5 38 osdmap NOUP flag is set, waiting for it to clear
2020-09-11T09:36:03.662 INFO:tasks.ceph.osd.3.smithi174.stderr:2020-09-11 09:36:03.663 7f0708463700 -1 osd.3 38 osdmap NOUP flag is set, waiting for it to clear
2020-09-11T09:36:08.722 INFO:tasks.workunit.client.0.smithi174.stderr:test_rados.TestIoctx.test_aio_read ... FAIL
.
.
.
2020-09-11T09:39:26.835 INFO:tasks.workunit.client.0.smithi174.stderr:======================================================================
2020-09-11T09:39:26.835 INFO:tasks.workunit.client.0.smithi174.stderr:FAIL: test_rados.TestIoctx.test_aio_read
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:----------------------------------------------------------------------
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:Traceback (most recent call last):
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:  File "/usr/lib/python2.7/site-packages/nose/case.py", line 197, in runTest
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:    self.test(*self.arg)
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:  File "/home/ubuntu/cephtest/clone.client.0/src/test/pybind/test_rados.py", line 755, in test_aio_read
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:    eq(sys.getrefcount(comp), 2)
2020-09-11T09:39:26.836 INFO:tasks.workunit.client.0.smithi174.stderr:AssertionError: 5 != 2
2020-09-11T09:39:26.837 INFO:tasks.workunit.client.0.smithi174.stderr:
2020-09-11T09:39:26.837 INFO:tasks.workunit.client.0.smithi174.stderr:----------------------------------------------------------------------
2020-09-11T09:39:26.837 INFO:tasks.workunit.client.0.smithi174.stderr:Ran 70 tests in 225.128s
2020-09-11T09:39:26.837 INFO:tasks.workunit.client.0.smithi174.stderr:
2020-09-11T09:39:26.837 INFO:tasks.workunit.client.0.smithi174.stderr:FAILED (failures=1)
2020-09-11T09:39:26.843 DEBUG:teuthology.orchestra.run:got remote process result: 1
2020-09-11T09:39:26.843 INFO:tasks.workunit:Stopping ['rados/test_python.sh'] on client.0...
2020-09-11T09:39:26.844 INFO:teuthology.orchestra.run.smithi174:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2020-09-11T09:39:27.114 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
.
.
.
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 182, in _raise_for_status
    node=self.hostname, label=self.label
teuthology.exceptions.CommandFailedError: Command failed (workunit test rados/test_python.sh) on smithi174 with status 1: 'mkdir -p -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=7d7cb99a4496a15a7a30c7e393a0b87fe8b0f964 TESTDIR="/home/ubuntu/cephtest" CEPH_ARGS="--cluster ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/workunits/rados/test_python.sh'
2020-09-11T09:39:27.153 ERROR:teuthology.run_tasks: Sentry event: https://sentry.ceph.com/sepia/teuthology/?query=0ab2d3c761d1486cb227e6605db7125a
Traceback (most recent call last):
</pre>

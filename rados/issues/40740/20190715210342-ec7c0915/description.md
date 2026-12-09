Run: http://pulpito.ceph.com/teuthology-2019-07-11_02:25:02-upgrade:luminous-x-mimic-distro-basic-smithi/
Job: 4110181 
Logs: http://qa-proxy.ceph.com/teuthology/teuthology-2019-07-11_02:25:02-upgrade:luminous-x-mimic-distro-basic-smithi/4110181/teuthology.log

<pre>
019-07-11T08:05:58.922 INFO:tasks.rados.rados.0.smithi107.stdout:1298: read oid 267 oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo snap -1
2019-07-11T08:05:58.922 INFO:tasks.rados.rados.0.smithi107.stdout:1298:  expect (ObjNum 556 snap 0 seq_num 556)
2019-07-11T08:05:58.922 INFO:tasks.rados.rados.0.smithi107.stdout: waiting on 16
2019-07-11T08:05:58.922 INFO:tasks.rados.rados.0.smithi107.stdout:1281:  finishing write tid 3 to smithi10738270-219 oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
2019-07-11T08:05:58.922 INFO:tasks.rados.rados.0.smithi107.stderr:Error: finished tid 3 when last_acked_tid was 5
2019-07-11T08:05:58.923 DEBUG:teuthology.orchestra.run:got remote process result: None
2019-07-11T08:05:58.924 ERROR:teuthology:Uncaught exception (Hub)
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/virtualenv/local/lib/python2.7/site-packages/gevent/greenlet.py", line 536, in run
    result = self._run(*self.args, **self.kwargs)
  File "/home/teuthworker/src/git.ceph.com_ceph_mimic/qa/tasks/rados.py", line 258, in thread
    run.wait(tests.itervalues())
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 461, in wait
    proc.wait()
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 162, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 180, in _raise_for_status
    raise CommandCrashedError(command=self.command)
CommandCrashedError: Command crashed: 'CEPH_CLIENT_ID=0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage ceph_test_rados --max-ops 4000 --objects 500 --max-in-flight 16 --size 4000000 --min-stride-size 400000 --max-stride-size 800000 --max-seconds 0 --op read 45 --op write 45 --op delete 10 --pool unique_pool_15'

</pre>

Observed during:
https://pulpito.ceph.com/akupczyk-2025-02-03_16:48:13-rados-aclamk-testing-nauvoo-2025-01-29-1806-b-distro-default-smithi/8112090/

I seems like admin socket command was delivered to mon.i .
Logs indicate that mon.i is up and running.
I am unable to see in the log if command was received and processed. 
Nevertheless thrash_store function fails.

<pre>
2025-02-04T01:33:57.551 INFO:tasks.mon_thrash.mon_thrasher:thrashing mon.i
2025-02-04T01:33:57.551 INFO:tasks.mon_thrash.mon_thrasher:thrashing mon.i store
2025-02-04T01:33:57.551 DEBUG:teuthology.orchestra.run.smithi078:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph tell mon.i sync_force --yes-i-really-mean-it
.....
2025-02-04T01:34:13.731 INFO:teuthology.orchestra.run.smithi078.stderr:Error ENXIO: problem getting command descriptions from mon.i
2025-02-04T01:34:13.735 DEBUG:teuthology.orchestra.run:got remote process result: 6
2025-02-04T01:34:13.735 ERROR:tasks.mon_thrash.mon_thrasher:exception:
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_ceph-c_d863f9e916bc083d1553fc081d7170efbf9c8a47/qa/tasks/mon_thrash.py", line 272, in do_thrash
    self._do_thrash()
  File "/home/teuthworker/src/git.ceph.com_ceph-c_d863f9e916bc083d1553fc081d7170efbf9c8a47/qa/tasks/mon_thrash.py", line 351, in _do_thrash
    self.thrash_store(mon)
  File "/home/teuthworker/src/git.ceph.com_ceph-c_d863f9e916bc083d1553fc081d7170efbf9c8a47/qa/tasks/mon_thrash.py", line 195, in thrash_store
    out = self.manager.raw_cluster_cmd(
  File "/home/teuthworker/src/git.ceph.com_ceph-c_d863f9e916bc083d1553fc081d7170efbf9c8a47/qa/tasks/ceph_manager.py", line 1696, in raw_cluster_cmd
    return self.run_cluster_cmd(**kwargs).stdout.getvalue()
......
teuthology.exceptions.CommandFailedError: Command failed on smithi078 with status 6: 'sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph tell mon.i sync_force --yes-i-really-mean-it'
</pre>

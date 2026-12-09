Run: http://pulpito.ceph.com/teuthology-2019-06-14_02:25:02-upgrade:luminous-x-nautilus-distro-basic-smithi/
Jobs: '4030127', '4030131', '4030115', '4030143', '4030120', '4030129', '4030114', '4030144', '4030113', '4030128', '4030121', '4030130', '4030142', '4030126', '4030136', '4030137'
Logs: http://qa-proxy.ceph.com/teuthology/teuthology-2019-06-14_02:25:02-upgrade:luminous-x-nautilus-distro-basic-smithi/4030130/teuthology.log

<pre>
2019-06-14T12:32:38.594 INFO:teuthology.misc.health.smithi062.stderr:2019-06-14 12:32:38.610 7f5ae4968700 -1 asok(0x7f5ae0000bf0) AdminSocketConfigObs::init: failed: AdminSocket::bind_and_listen: failed to bind the UNIX domain socket to '/var/run/ceph/ceph-client.admin.74458.asok': (13) Permission denied
2019-06-14T12:32:38.865 INFO:teuthology.misc.health.smithi062.stdout:HEALTH_WARN Legacy BlueStore stats reporting detected on 8 OSD(s)
2019-06-14T12:32:38.877 DEBUG:teuthology.misc:Ceph health: HEALTH_WARN Legacy BlueStore stats reporting detected on 8 OSD(s)
2019-06-14T12:32:39.878 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 89, in run_tasks
    manager.__enter__()
  File "/usr/lib/python2.7/contextlib.py", line 17, in __enter__
    return self.gen.next()
  File "/home/teuthworker/src/git.ceph.com_ceph_nautilus/qa/tasks/ceph.py", line 1639, in restart
    healthy(ctx=ctx, config=dict(cluster=cluster))
  File "/home/teuthworker/src/git.ceph.com_ceph_nautilus/qa/tasks/ceph.py", line 1484, in healthy
    ceph_cluster=cluster_name,
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/misc.py", line 935, in wait_until_healthy
    while proceed():
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/contextutil.py", line 132, in __call__
    raise MaxWhileTries(error_msg)
MaxWhileTries: 'wait_until_healthy' reached maximum tries (150) after waiting for 900 seconds
</pre>

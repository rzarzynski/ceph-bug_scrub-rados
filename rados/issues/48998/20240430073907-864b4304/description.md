<pre>
2021-01-23T17:27:16.859 INFO:tasks.ceph:Waiting for all PGs to be active+clean and split+merged, waiting on ['2.f', '2.a', '2.7', '2.1', '2.2', '2.5', '2.4'] to go clean
2021-01-23T17:27:36.860 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/contextutil.py", line 33, in nested
    yield vars
  File "/home/teuthworker/src/git.ceph.com_ceph_master/qa/tasks/ceph.py", line 1892, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/git.ceph.com_ceph_master/qa/tasks/ceph.py", line 1234, in osd_scrub_pgs
    raise RuntimeError("Scrubbing terminated -- not all pgs were active and clean.")
RuntimeError: Scrubbing terminated -- not all pgs were active and clean.
</pre>

rados/singleton/{all/lost-unfound mon_election/classic msgr-failures/few msgr/async-v2only objectstore/bluestore-stupid rados supported-random-distro$/{ubuntu_latest}}

/a/teuthology-2021-01-23_07:01:02-rados-master-distro-basic-gibba/5819560

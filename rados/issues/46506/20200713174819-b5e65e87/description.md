<pre>
2020-07-12T15:10:24.012 INFO:tasks.ceph.ceph_manager.ceph:recovered!
2020-07-12T15:10:24.013 DEBUG:teuthology.run_tasks:Unwinding manager ceph
2020-07-12T15:10:24.459 INFO:tasks.ceph.ceph_manager.ceph:Canceling any pending splits or merges...
2020-07-12T15:10:24.460 INFO:teuthology.orchestra.run.smithi158:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph --log-early osd dump --format=json
</pre>

<pre>
2020-07-12T15:24:56.218 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/contextutil.py", line 33, in nested
    yield vars
  File "/home/teuthworker/src/git.ceph.com_ceph_master/qa/tasks/ceph.py", line 1838, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/git.ceph.com_ceph_master/qa/tasks/ceph.py", line 1255, in osd_scrub_pgs
    raise RuntimeError('Exiting scrub checking -- not all pgs scrubbed.')
RuntimeError: Exiting scrub checking -- not all pgs scrubbed.
</pre>

rados/thrash-erasure-code-shec/{ceph clusters/{fixed-4 openstack} msgr-failures/osd-delay objectstore/bluestore-comp-zlib rados recovery-overrides/{more-partial-recovery} supported-random-distro$/{centos_8} thrashers/careful thrashosds-health workloads/ec-rados-plugin=shec-k=4-m=3-c=2}

/a/teuthology-2020-07-12_07:01:02-rados-master-distro-basic-smithi/5217392

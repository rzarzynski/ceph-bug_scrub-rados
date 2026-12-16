<pre>
2020-10-28T09:09:10.147 INFO:tasks.ceph:pgid 1.7 last_scrub_stamp 2020-10-28T08:43:48.710032+0000 time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=43, tm_sec=48, tm_wday=2, tm_yday=302, tm_isdst=-1) <= time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=54, tm_sec=24, tm_wday=2, tm_yday=302, tm_isdst=0)
2020-10-28T09:09:10.147 INFO:tasks.ceph:pgid 2.3 last_scrub_stamp 2020-10-28T08:43:55.800877+0000 time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=43, tm_sec=55, tm_wday=2, tm_yday=302, tm_isdst=-1) <= time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=54, tm_sec=24, tm_wday=2, tm_yday=302, tm_isdst=0)
2020-10-28T09:09:10.148 INFO:tasks.ceph:pgid 1.3 last_scrub_stamp 2020-10-28T08:43:48.710032+0000 time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=43, tm_sec=48, tm_wday=2, tm_yday=302, tm_isdst=-1) <= time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=54, tm_sec=24, tm_wday=2, tm_yday=302, tm_isdst=0)
2020-10-28T09:09:10.149 INFO:tasks.ceph:pgid 2.d last_scrub_stamp 2020-10-28T08:43:55.800877+0000 time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=43, tm_sec=55, tm_wday=2, tm_yday=302, tm_isdst=-1) <= time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=54, tm_sec=24, tm_wday=2, tm_yday=302, tm_isdst=0)
2020-10-28T09:09:10.150 INFO:tasks.ceph:pgid 2.17 last_scrub_stamp 2020-10-28T08:43:55.800877+0000 time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=43, tm_sec=55, tm_wday=2, tm_yday=302, tm_isdst=-1) <= time.struct_time(tm_year=2020, tm_mon=10, tm_mday=28, tm_hour=8, tm_min=54, tm_sec=24, tm_wday=2, tm_yday=302, tm_isdst=0)
2020-10-28T09:09:10.150 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/contextutil.py", line 33, in nested
    yield vars
  File "/home/teuthworker/src/git.ceph.com_ceph_master/qa/tasks/ceph.py", line 1875, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/git.ceph.com_ceph_master/qa/tasks/ceph.py", line 1277, in osd_scrub_pgs
    raise RuntimeError('Exiting scrub checking -- not all pgs scrubbed.')
</pre>

/a/teuthology-2020-10-28_07:01:02-rados-master-distro-basic-smithi/5567239

Usually we see this when some PGs are not active+clean but here they are.

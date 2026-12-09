Failure: /a/yuriw-2024-10-13_19:06:13-rados-wip-yuri4-testing-2024-10-13-0836-distro-default-smithi/7945113

<pre>
2024-10-14T00:50:11.113 INFO:tasks.ceph:pgid 2.5 last_scrub_stamp 2024-10-14T00:49:30.634967+0000 time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=49, tm_sec=30, tm_wday=0, tm_yday=288, tm_isdst=-1) <= time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=50, tm_sec=2, tm_wday=0, tm_yday=288, tm_isdst=0)
2024-10-14T00:50:11.114 INFO:tasks.ceph:pgid 2.4 last_scrub_stamp 2024-10-14T00:00:30.584688+0000 time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=0, tm_sec=30, tm_wday=0, tm_yday=288, tm_isdst=-1) <= time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=50, tm_sec=2, tm_wday=0, tm_yday=288, tm_isdst=0)
2024-10-14T00:50:11.114 INFO:tasks.ceph:pgid 2.1 last_scrub_stamp 2024-10-14T00:49:03.498608+0000 time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=49, tm_sec=3, tm_wday=0, tm_yday=288, tm_isdst=-1) <= time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=50, tm_sec=2, tm_wday=0, tm_yday=288, tm_isdst=0)
2024-10-14T00:50:11.114 INFO:tasks.ceph:pgid 2.3 last_scrub_stamp 2024-10-14T00:49:41.448573+0000 time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=49, tm_sec=41, tm_wday=0, tm_yday=288, tm_isdst=-1) <= time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=50, tm_sec=2, tm_wday=0, tm_yday=288, tm_isdst=0)
2024-10-14T00:50:11.114 INFO:tasks.ceph:pgid 1.0 last_scrub_stamp 2024-10-14T00:49:20.024609+0000 time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=49, tm_sec=20, tm_wday=0, tm_yday=288, tm_isdst=-1) <= time.struct_time(tm_year=2024, tm_mon=10, tm_mday=14, tm_hour=0, tm_min=50, tm_sec=2, tm_wday=0, tm_yday=288, tm_isdst=0)
2024-10-14T00:50:11.114 INFO:tasks.ceph:Still waiting for all pgs to be scrubbed.
</pre>

Later:
<pre>

2024-10-14T01:03:26.384 INFO:tasks.ceph:Still waiting for all pgs to be scrubbed.
2024-10-14T01:04:27.389 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_e2eb3a97c43341ca720d42f59fa1648ddab2267a/teuthology/contextutil.py", line 32, in nested
    yield vars
  File "/home/teuthworker/src/github.com_ceph_ceph-c_37c1cac0a98149a01297c3aa5f4cf7a3455b3c9b/qa/tasks/ceph.py", line 2000, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_37c1cac0a98149a01297c3aa5f4cf7a3455b3c9b/qa/tasks/ceph.py", line 1376, in osd_scrub_pgs
    raise RuntimeError('Exiting scrub checking -- not all pgs scrubbed.')
RuntimeError: Exiting scrub checking -- not all pgs scrubbed.

</pre>

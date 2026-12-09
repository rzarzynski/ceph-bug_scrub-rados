<pre>
2021-03-17T00:29:07.666 INFO:tasks.ceph:pgid 2.7f last_scrub_stamp 2021-03-16T23:59:46.873365+0000 time.struct_time(tm_year=2021, tm_mon=3, tm_mday=16, tm_hour=23, tm_min=59, tm_sec=46, tm_wday=1, tm_yday=75, tm_isdst=-1) <= time.struct_time(tm_year=2021, tm_mon=3, tm_mday=17, tm_hour=0, tm_min=8, tm_sec=27, tm_wday=2, tm_yday=76, tm_isdst=0)
2021-03-17T00:29:07.667 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_b96569170f15eae4604f361990ea65737b28dff1/teuthology/contextutil.py", line 33, in nested
    yield vars
  File "/home/teuthworker/src/git.ceph.com_ceph-c_28d383a7778b37b4ae7e48d1f4a054c4b4139cb1/qa/tasks/ceph.py", line 1893, in task
    osd_scrub_pgs(ctx, config)
  File "/home/teuthworker/src/git.ceph.com_ceph-c_28d383a7778b37b4ae7e48d1f4a054c4b4139cb1/qa/tasks/ceph.py", line 1281, in osd_scrub_pgs
    raise RuntimeError('Exiting scrub checking -- not all pgs scrubbed.')
RuntimeError: Exiting scrub checking -- not all pgs scrubbed.
</pre>

/a/sage-2021-03-16_20:18:15-rados-wip-sage2-testing-2021-03-16-0838-pacific-distro-basic-smithi/5971648
More in /a/sage-2021-03-16_20:18:15-rados-wip-sage2-testing-2021-03-16-0838-pacific-distro-basic-smithi

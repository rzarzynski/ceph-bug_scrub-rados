<pre>
2021-05-18T07:18:03.563 INFO:tasks.ceph:Still waiting for all pgs to be scrubbed.
2021-05-18T07:18:05.663 INFO:tasks.ceph.osd.0.smithi005.stderr:2021-05-18T07:18:05.662+0000 7fb5d3133700 -1 log_channel(cluster) log [ERR] : 5.5s0 deep-scrub : stat mismatch, got 0/1 objects, 0/0 clones, 0/1 dirty, 0/0 omap, 0/0 pinned, 0/0 hit_set_archive, 0/0 whiteouts, 0/4194304 bytes, 0/0 manifest objects, 0/0 hit_set_archive bytes.
2021-05-18T07:18:05.663 INFO:tasks.ceph.osd.0.smithi005.stderr:2021-05-18T07:18:05.662+0000 7fb5d3133700 -1 log_channel(cluster) log [ERR] : 5.5 deep-scrub 1 errors
</pre>

From: /ceph/teuthology-archive/pdonnell-2021-05-18_06:01:30-fs-wip-pdonnell-testing-20210518.025642-distro-basic-smithi/6119734/teuthology.log

With ec pool.

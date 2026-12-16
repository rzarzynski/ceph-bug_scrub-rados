<pre>
2021-11-02T14:46:34.713 INFO:tasks.ceph:Scrubbing osd.0
2021-11-02T14:46:34.714 DEBUG:teuthology.orchestra.run.smithi008:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph tell osd.0 config set osd_debug_deep_scrub_sleep 0
2021-11-02T14:46:34.872 INFO:teuthology.orchestra.run.smithi008.stdout:{
2021-11-02T14:46:34.873 INFO:teuthology.orchestra.run.smithi008.stdout:    "success": "osd_debug_deep_scrub_sleep = '0.000000' (not observed, change may require restart) "
2021-11-02T14:46:34.873 INFO:teuthology.orchestra.run.smithi008.stdout:}
2021-11-02T14:46:34.885 DEBUG:teuthology.orchestra.run.smithi008:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd deep-scrub 0
2021-11-02T14:46:35.188 INFO:teuthology.orchestra.run.smithi008.stderr:instructed osd(s) 0 to deep-scrub
2021-11-02T14:46:35.199 INFO:tasks.ceph:Scrubbing osd.1
2021-11-02T14:46:35.199 DEBUG:teuthology.orchestra.run.smithi008:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph tell osd.1 config set osd_debug_deep_scrub_sleep 0
2021-11-02T14:46:35.343 INFO:teuthology.orchestra.run.smithi008.stdout:{
2021-11-02T14:46:35.343 INFO:teuthology.orchestra.run.smithi008.stdout:    "success": "osd_debug_deep_scrub_sleep = '0.000000' (not observed, change may require restart) "
2021-11-02T14:46:35.343 INFO:teuthology.orchestra.run.smithi008.stdout:}
2021-11-02T14:46:35.354 DEBUG:teuthology.orchestra.run.smithi008:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd deep-scrub 1
2021-11-02T14:46:35.654 INFO:teuthology.orchestra.run.smithi008.stderr:instructed osd(s) 1 to deep-scrub
2021-11-02T14:46:35.664 INFO:tasks.ceph:Scrubbing osd.2
</pre>

<pre>
failure_reason: '"2021-11-02T14:37:56.579360+0000 mon.a (mon.0) 879 : cluster [WRN]
  Health check failed: Degraded data redundancy: 3/1164 objects degraded (0.258%),
  3 pgs degraded (PG_DEGRADED)" in cluster log'
flavor: default
</pre>

although RBD tests finish fine, this is seen when trying to wind-up the tests.

/ceph/teuthology-archive/ideepika-2021-11-02_12:33:30-rbd-wip-ssd-cache-testing-distro-basic-smithi/6477559/teuthology.log

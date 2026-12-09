/a/yuriw-2026-05-21_13:46:07-fs-tentacle-release-distro-default-trial/226181

<pre>
2026-05-21T19:32:31.251 INFO:teuthology.orchestra.run.trial169.stderr:2026-05-21T19:32:31.250+0000 7fd3687fb640  1 -- 10.20.193.169:0/3149754813 --> [v2:10.20.193.169:3300/0,v1:10.20.193.169:6789/0] -- mon_command({"prefix": "fs new", "fs_name": "cephfs2", "metadata": "cephfs2_metadata", "data": "cephfs2_data"} v 0) -- 0x7fd3600524a0 con 0x7fd3600af880
2026-05-21T19:32:41.110 INFO:teuthology.orchestra.run.trial169.stderr:2026-05-21T19:32:41.110+0000 7fd3477fe640  1 -- 10.20.193.169:0/3149754813 --> [v2:10.20.193.169:3300/0,v1:10.20.193.169:6789/0] -- mon_subscribe({osdmap=134}) -- 0x7fd33c003590 con 0x7fd3600af880
2026-05-21T19:32:45.321 DEBUG:teuthology.orchestra.run.trial169:> sudo logrotate /etc/logrotate.d/ceph-test.conf
2026-05-21T19:32:45.323 DEBUG:teuthology.orchestra.run.trial173:> sudo logrotate /etc/logrotate.d/ceph-test.conf
2026-05-21T19:32:51.324 INFO:tasks.ceph.osd.7.trial173.stderr:2026-05-21T19:32:51.337+0000 7f468805d640 -1 osd.7 133 heartbeat_check: no reply from 10.20.193.169:6806 osd.1 since back 2026-05-21T19:32:25.825805+0000 front 2026-05-21T19:32:46.226819+0000 (oldest deadline 2026-05-21T19:32:51.125794+0000)
2026-05-21T19:32:51.325 INFO:tasks.ceph.osd.7.trial173.stderr:2026-05-21T19:32:51.337+0000 7f468805d640 -1 osd.7 133 heartbeat_check: no reply from 10.20.193.169:6811 osd.3 since back 2026-05-21T19:32:25.825837+0000 front 2026-05-21T19:32:46.226829+0000 (oldest deadline 2026-05-21T19:32:51.125794+0000)
2026-05-21T19:32:51.344 INFO:tasks.ceph.osd.2.trial169.stderr:2026-05-21T19:32:51.345+0000 7f953f189640 -1 osd.2 133 heartbeat_check: no reply from 10.20.193.173:6822 osd.6 since back 2026-05-21T19:32:51.312168+0000 front 2026-05-21T19:32:26.610963+0000 (oldest deadline 2026-05-21T19:32:51.310845+0000)
2026-05-21T19:32:51.875 INFO:tasks.ceph.osd.5.trial173.stderr:2026-05-21T19:32:51.887+0000 7fca2ffd5640 -1 osd.5 133 heartbeat_check: no reply from 10.20.193.169:6806 osd.1 since back 2026-05-21T19:32:30.205939+0000 front 2026-05-21T19:32:51.707294+0000 (oldest deadline
 2026-05-21T19:32:51.305885+0000)
2026-05-21T19:32:52.318 INFO:tasks.ceph.osd.7.trial173.stderr:2026-05-21T19:32:52.330+0000 7f468805d640 -1 osd.7 133 heartbeat_check: no reply from 10.20.193.169:6806 osd.1 since back 2026-05-21T19:32:25.825805+0000 front 2026-05-21T19:32:52.127074+0000 (oldest deadline
 2026-05-21T19:32:51.125794+0000)
2026-05-21T19:32:52.318 INFO:tasks.ceph.osd.7.trial173.stderr:2026-05-21T19:32:52.330+0000 7f468805d640 -1 osd.7 133 heartbeat_check: no reply from 10.20.193.169:6811 osd.3 since back 2026-05-21T19:32:25.825837+0000 front 2026-05-21T19:32:52.127114+0000 (oldest deadline
 2026-05-21T19:32:51.125794+0000)
2026-05-21T19:32:52.391 INFO:tasks.ceph.osd.2.trial169.stderr:2026-05-21T19:32:52.392+0000 7f953f189640 -1 osd.2 133 heartbeat_check: no reply from 10.20.193.173:6822 osd.6 since back 2026-05-21T19:32:51.312168+0000 front 2026-05-21T19:32:26.610963+0000 (oldest deadline
 2026-05-21T19:32:51.310845+0000)
2026-05-21T19:32:52.849 INFO:tasks.ceph.osd.5.trial173.stderr:2026-05-21T19:32:52.861+0000 7fca2ffd5640 -1 osd.5 133 heartbeat_check: no reply from 10.20.193.169:6806 osd.1 since back 2026-05-21T19:32:30.205939+0000 front 2026-05-21T19:32:51.707294+0000 (oldest deadline
 2026-05-21T19:32:51.305885+0000)
</pre>

Is the really network related? Nothing in the kernel ring buffer in terms of kernel panic that could have caused the OSDs to miss heartbeat checks (there has been an instance in the past).

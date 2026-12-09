/a/skanta-2026-04-13_14:09:46-rados-wip-bharath11-testing-2026-04-13-1517-distro-default-trial/148463

rados/singleton/{all/stretch-mode-5-mons-8-osds

Failed due to a slow request in the rbd pool

<pre>
cluster [WRN] 1 slow requests (by type [ 'delayed' : 1 ] most affected pool [ 'rbd' : 1 ])" in cluster log
</pre>

slow ops in the log:
<pre>
2026-04-13T14:56:42.978 INFO:tasks.ceph.osd.7.trial150.stderr:2026-04-13T14:56:42.970+0000 7fe793c0f640 -1 osd.7 42 get_health_metrics reporting 1 slow ops, oldest is osd_op(client.4180.0:1 1.2 1.7c339972 (undecoded) ondisk+retry+read+known_if_redirected+supports_pool_eio e42)
2026-04-13T14:56:43.688 INFO:tasks.ceph.mon.d.trial150.stderr:2026-04-13T14:56:43.678+0000 7fdb275ed640 -1 mon.d@4(peon) e10 get_health_metrics reporting 4 slow ops, oldest is osd_alive(want up_thru 42 have 42)
2026-04-13T14:56:44.021 INFO:tasks.ceph.osd.7.trial150.stderr:2026-04-13T14:56:44.014+0000 7fe793c0f640 -1 osd.7 42 get_health_metrics reporting 1 slow ops, oldest is osd_op(client.4180.0:1 1.2 1.7c339972 (undecoded) ondisk+retry+read+known_if_redirected+supports_pool_eio e42)
</pre>

osd.7 shows an op taking 32.425095 seconds:
<pre>
2026-04-13T14:56:44.778+0000 7fe77f8be640 10 osd.7 43 dequeue_op osd_op(client.4180.0:1 1.2 1.7c339972 (undecoded) ondisk+retry+read+known_if_redirected+supports_pool_eio e42) v9 prio 63 cost 16 latency 32.425095 osd_op(client.4180.0:1 1.2 1.7c339972 (undecoded) ondisk+retry+read+known_if_redirected+supports_pool_eio e42) v9 pg pg[1.2( v 18'2 lc 17'1 (0'0,18'2] local-lis/les=42/43 n=1 ec=15/15 lis/c=42/15 les/c/f=43/16/0 sis=42) [7,4,3] r=0 lpr=42 pi=[15,42)/1 crt=18'2 lcod 0'0 mlcod 0'0 active+degraded m=1 mbc={255={(1+2)=1}}]
</pre>

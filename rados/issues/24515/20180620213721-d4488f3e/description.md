This seems to be rhel specific

Run: http://pulpito.ceph.com/yuriw-2018-06-12_21:09:43-fs-master-distro-basic-smithi/
Jobs: '2659781', '2659792', '2659770', '2659840'
Logs: http://qa-proxy.ceph.com/teuthology/yuriw-2018-06-12_21:09:43-fs-master-distro-basic-smithi/2659781/teuthology.log

<pre>
2018-06-13T03:57:47.950 INFO:teuthology.orchestra.run.smithi075.stdout:2018-06-13 03:05:37.853886 mon.a (mon.0) 197 : cluster [WRN] Health check failed: 1 slow ops, oldest one blocked for 32 sec, mon.c has slow ops (SLOW_OPS)
....
2018-06-13T04:09:34.350 INFO:teuthology.run:Summary data:
{description: 'fs/snaps/{begin.yaml clusters/fixed-2-ucephfs.yaml mount/fuse.yaml
    objectstore-ec/bluestore-comp.yaml overrides/{debug.yaml frag_enable.yaml whitelist_health.yaml
    whitelist_wrongly_marked_down.yaml} supported-random-distros$/{rhel_latest.yaml}
    tasks/snaptests.yaml}', duration: 4418.809953927994, failure_reason: '"2018-06-13
    03:05:37.853886 mon.a (mon.0) 197 : cluster [WRN] Health check failed: 1 slow
    ops, oldest one blocked for 32 sec, mon.c has slow ops (SLOW_OPS)" in cluster
    log', flavor: basic, owner: scheduled_yuriw@teuthology, success: false}

</pre>

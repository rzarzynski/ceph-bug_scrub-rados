/a/lflores-2025-12-02_17:29:40-rados-wip-lflores-testing-4-2025-12-01-1527-distro-default-smithi/8635923
<pre>
2025-12-02T18:27:07.752 INFO:tasks.ceph.osd.13.smithi153.stderr:2025-12-02T18:27:07.748+0000 7f92b518a640 -1 log_channel(cluster) log [ERR] : 3.e scrub : stat mismatch, got 24/23 objects, 0/0 clones, 24/23 dirty, 0/0 omap, 0/0 pinned, 0/0 hit_set_archive, 0/0 whiteouts, 70041204/67603991 bytes, 0/0 manifest objects, 0/0 hit_set_archive bytes.
2025-12-02T18:27:07.752 INFO:tasks.ceph.osd.13.smithi153.stderr:2025-12-02T18:27:07.748+0000 7f92b518a640 -1 log_channel(cluster) log [ERR] : 3.e scrub 1 errors
...
2025-12-02T18:30:53.615 INFO:teuthology.orchestra.run.smithi142.stdout:2025-12-02T18:27:07.751210+0000 osd.13 (osd.13) 19 : cluster [ERR] 3.e scrub : stat mismatch, got 24/23 objects, 0/0 clones, 24/23 dirty, 0/0 omap, 0/0 pinned, 0/0 hit_set_archive, 0/0 whiteouts, 70041204/67603991 bytes, 0/0 manifest objects, 0/0 hit_set_archive bytes.
</pre>

First mention of inconsistencies for pg 3.e on osd.13: 
<pre>
2025-12-02T18:27:07.744+0000 7f92b1182640 15 osd.13 pg_epoch: 148 pg[3.e( v 142'256 (139'253,142'256] local-lis/les=95/96 n=23 ec=32/32 lis/c=95/95 les/c/f=96/96/0 sis=95) [13,11,10] r=0 lpr=95 crt=142'256 lcod 142'255 mlcod 142'255 active+clean+scrubbing(periodic-regular)] scrubber<Session/Act/WaitReplicas>:  b.e.: inconsistents: object errors #: 0  auth list #: 3  cur_missing #: 0  cur_incon #: 0
</pre>

ec_optimizations was not part of this test:

description: rados/thrash/{0-size-min-size-overrides/3-size-2-min-size 1-pg-log-overrides/short_pg_log
    2-recovery-overrides/{more-active-recovery} 3-scrub-overrides/{max-simultaneous-scrubs-3}
    backoff/peering_and_degraded ceph clusters/{fixed-4} crc-failures/default d-balancer/crush-compat
    mon_election/connectivity msgr-failures/osd-dispatch-delay msgr/async objectstore/{bluestore/{alloc$/{stupid}
    base mem$/{low} onode-segment$/{none} write$/{v1/{compr$/{no$/{no}} v1}}}} rados
    supported-random-distro$/{ubuntu_latest} thrashers/default thrashosds-health workloads/write_fadvise_dontneed}

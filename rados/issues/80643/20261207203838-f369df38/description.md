/a/skanta-2026-09-06_15:27:24-rados-wip-bharath4-testing-20260906.123456-main-distro-default-trial/541271

Description: rados/singleton/{all/thrash-backfill-full mon_election/classic msgr-failures/none msgr/async objectstore/{bluestore/{alloc$/{avl} base mem$/{low} onode-segment$/{512K-onoff} write$/{random/{compr$/{no$/{no}} random}}}} rados supported-random-distro/{centos_9.stream}}

<pre>
2026-09-06T18:40:14.479 INFO:teuthology.orchestra.run.trial080.stdout:2026-09-06T18:09:19.318999+0000 mon.a (mon.0) 364 : cluster [WRN] Health check failed: 2 pool(s) nearfull (POOL_NEARFULL)
</pre>

Similar to https://tracker.ceph.com/issues/74518 but a different workload so creating a new ticket. As with that one, we should evaluate the workload that was being run here and see if it needs to be adjusted or if the warning is expected.

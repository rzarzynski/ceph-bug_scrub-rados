_Analyzed by the qa_triage tool, with an AI analysis that a person checked before filing it._

Seen in 1 job of skanta-2026-11-22_06:55:25-rados-wip-bharath24-testing-20261121.060642-main-distro-default-trial:
* https://pulpito.ceph.com/skanta-2026-11-22_06:55:25-rados-wip-bharath24-testing-20261121.060642-main-distro-default-trial/783138/

Failure: "2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]" in cluster log

What the analysis found:

osd.1 logged '[WRN] PG 2.9 marked LAGGY' after its read lease ran out while the job ran with 'ms inject socket failures: 1000'. The cluster-log check at teardown failed the job because this test's log-ignorelist has no 'marked LAGGY' entry.

What qa_triage's checks found:

<pre>
1. What went wrong first? cluster-log: the cluster log has an error or warning that the job does not ignore: "2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]" in cluster log
   teuthology.log:3972573: 2026-11-22T10:03:15.556 INFO:teuthology.orchestra.run.trial059.stdout:2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]
2. What did the cluster log report, and which daemon? message: osd.1 logged [WRN] PG 2.9 marked LAGGY; acting [1,4,0]
   teuthology.log:3972573: 2026-11-22T10:03:15.556 INFO:teuthology.orchestra.run.trial059.stdout:2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]
3. Why did the daemon log an error reading the object? laggy-socket-failures: osd.1 marked a PG LAGGY at 09:34:42: its read lease ran out while the job injected messenger socket failures, which broke the heartbeat connections; the warning is benign and the PG recovers, but the test's log-ignorelist does not cover 'marked LAGGY'
   remote/trial059/log/ceph-osd.1.log.gz:21108143: 2026-11-22T09:34:42.832+0000 7d54eb7e26c0 10 osd.1 pg_epoch: 98 pg[2.9( v 39'5328 (0'0,39'5328] local-lis/les=16/17 n=333 ec=16/16 lis/c=16/16 les/c/f=17/17/0 sis=16) [1,4,0] r=0 lpr=16 crt=39'5328 lcod 39'5327 mlcod 39'5327 active+clean] check_laggy mnow 226.174530029s > readable_until 226.17424011
   teuthology.log:38:           ms inject socket failures: 1000
Conclusive: cluster-log/message/laggy-socket-failures.
Facts: task=; level=WRN; message=PG 2.9 marked LAGGY; acting [1,4,0]; reporter=osd.1
</pre>

The lines that show it:

<pre>
teuthology.log:3972573: 2026-11-22T10:03:15.556 INFO:teuthology.orchestra.run.trial059.stdout:2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]
teuthology.log:3972573: 2026-11-22T10:03:15.556 INFO:teuthology.orchestra.run.trial059.stdout:2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]
remote/trial059/log/ceph-osd.1.log.gz:21108143: 2026-11-22T09:34:42.832+0000 7d54eb7e26c0 10 osd.1 pg_epoch: 98 pg[2.9( v 39'5328 (0'0,39'5328] local-lis/les=16/17 n=333 ec=16/16 lis/c=16/16 les/c/f=17/17/0 sis=16) [1,4,0] r=0 lpr=16 crt=39'5328 lcod 39'5327 mlcod 39'5327 active+clean] check_laggy mnow 226.174530029s > readable_until 226.174240112s
teuthology.log:38:           ms inject socket failures: 1000
...
2026-11-22T10:03:15.556 INFO:teuthology.orchestra.run.trial059.stdout:2026-11-22T09:34:42.833882+0000 osd.1 (osd.1) 3 : cluster [WRN] PG 2.9 marked LAGGY; acting [1,4,0]
</pre>

_Analyzed by the qa_triage tool, with an AI analysis that a person checked before filing it._

Seen in 1 job of skanta-2026-11-26_03:45:45-rados-wip-bharath21-testing-20261126.005219-main-distro-default-trial:
* https://pulpito.ceph.com/skanta-2026-11-26_03:45:45-rados-wip-bharath21-testing-20261126.005219-main-distro-default-trial/793453/

Failure:
<pre>
2026-11-26T05:39:53.188 INFO:tasks.workunit.client.0.trial065.stdout:[       OK ] TestClsSDK.TestSDKCoverageWrite/FastEC (2027 ms)
2026-11-26T05:39:53.188 INFO:tasks.workunit.client.0.trial065.stdout:[ RUN      ] TestClsSDK.TestSDKCoverageReplay/Replicated
2026-11-26T05:39:53.203 INFO:tasks.workunit.client.0.trial065.stdout:[       OK ] TestClsSDK.TestSDKCoverageReplay/Replicated (15 ms)
2026-11-26T05:39:53.203 INFO:tasks.workunit.client.0.trial065.stdout:[ RUN      ] TestClsSDK.TestSDKCoverageReplay/FastEC
2026-11-26T05:39:53.206 INFO:tasks.ceph.osd.4.trial074.stderr:2026-11-26T05:39:53.204+0000 7f601135f6c0 -1 log_channel(cluster) log [ERR] : Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
2026-11-26T05:39:53.208 INFO:tasks.workunit.client.0.trial065.stdout:[       OK ] TestClsSDK.TestSDKCoverageReplay/FastEC (5 ms)
</pre>

What the analysis found:

The job is rados/verify tasks/rados_cls_all (the cls test suite, lockdep validator) and it ran its workload to completion; what failed it was the teardown scan of the cluster log, which found an un-ignored [ERR] from osd.4 while the cls SDK coverage test was running against a Fast-EC (optimized EC) pool. In osd.4's own log the error is an EC sub-read of the object returning ENOENT one millisecond after the EC-optimized CLS CALL on that object had already got its sync-read result and then deleted the object, so the redundant sub-read raced the delete; no data was lost and no result was needed, but handle_sub_read logs the ENOENT at [ERR] level (it only suppresses it on fast_read pools), which the job's ignorelist does not cover. I agree with the tool that this is a new problem: no candidate record's cause describes a Fast-EC redundant sub-read racing a CLS delete (none of their confirm checks even ran), and none of the four PRs under test touches the OSD/EC read path — they change the async messenger, mgr metric types, mgr module loading and the OSD monitor.

What qa_triage's checks found:

<pre>
1. What went wrong first? cluster-log: the cluster log has an error or warning that the job does not ignore: "2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head" in cluster log
   teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
2. What did the cluster log report, and which daemon? message: osd.4 logged [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
   teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
3. Why did the daemon log an error reading the object? fastec-read-enoent: osd.4 logged Error -2 (ENOENT) reading the object during TestSDKCoverageReplay on a FastEC pool: an EC sub-read of the object ran after the EC-optimized CLS CALL had deleted it
   remote/trial074/log/ceph-osd.4.log.gz:56808: 2026-11-26T05:32:57.882+0000 7f600cb566c0 20 osd.4 pg_epoch: 46 pg[4.1s0( empty local-lis/les=43/44 n=0 ec=42/42 lis/c=43/0 les/c/f=44/0/0 sis=43) [4,NONE,6]p4(0) r=0 lpr=43 pi=[42,43)/0 crt=0'0 mlcod 0'0 active+undersized mbc={}] do_op: spawning a coroutine for EC optimized CALL op
4. Why did the EC sub-read find the object missing? redundant-read-after-delete: osd.4 logged Error -2 reading 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head at 05:39:53: the CLS calls sync read had already completed at 05:39:53 from the first shard to answer (the sync read asks every shard, redundant reads), and the call then deleted the object at 05:39:53; the redundant sub-read to the primary's own shard ran after the delete, found the object gone, and handle_sub_read logged the ENOENT as [ERR] because it only treats it as harmless on pools with fast_read set. The read result was not needed and no data was lost: an OSD logging bug that the test's log-ignorelist does not cover
   remote/trial074/log/ceph-osd.4.log.gz:11659341: 2026-11-26T05:39:53.204+0000 7f601135f6c0  5 osd.4 pg_epoch: 361 pg[33.0s2( v 361'2 (0'0,361'2] local-lis/les=358/359 n=0 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 pct=361'1 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] handle_sub_read: Error -2 reading 33:1a7ece23:Te
   remote/trial074/log/ceph-osd.4.log.gz:11659213: 2026-11-26T05:39:53.203+0000 7f600d3576c0 20 osd.4 pg_epoch: 361 pg[33.0s2( v 361'1 (0'0,361'1] local-lis/les=358/359 n=1 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 crt=361'1 lcod 0'0 mlcod 0'0 active+clean]  EC sync read for 33:1a7ece23:TestSDKCoverageReplay%2fFast
   remote/trial074/log/ceph-osd.4.log.gz:11659223: 2026-11-26T05:39:53.203+0000 7f600d3576c0 10 osd.4 pg_epoch: 361 pg[33.0s2( v 361'1 (0'0,361'1] local-lis/les=358/359 n=1 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] do_osd_op 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_17956
Conclusive: cluster-log/message/fastec-read-enoent/redundant-read-after-delete.
Facts: task=; level=ERR; message=Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head; reporter=osd.4
</pre>

The lines that show it:

<pre>
teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
remote/trial074/log/ceph-osd.4.log.gz:56808: 2026-11-26T05:32:57.882+0000 7f600cb566c0 20 osd.4 pg_epoch: 46 pg[4.1s0( empty local-lis/les=43/44 n=0 ec=42/42 lis/c=43/0 les/c/f=44/0/0 sis=43) [4,NONE,6]p4(0) r=0 lpr=43 pi=[42,43)/0 crt=0'0 mlcod 0'0 active+undersized mbc={}] do_op: spawning a coroutine for EC optimized CALL op
remote/trial074/log/ceph-osd.4.log.gz:11659341: 2026-11-26T05:39:53.204+0000 7f601135f6c0  5 osd.4 pg_epoch: 361 pg[33.0s2( v 361'2 (0'0,361'2] local-lis/les=358/359 n=0 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 pct=361'1 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] handle_sub_read: Error -2 reading 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
remote/trial074/log/ceph-osd.4.log.gz:11659213: 2026-11-26T05:39:53.203+0000 7f600d3576c0 20 osd.4 pg_epoch: 361 pg[33.0s2( v 361'1 (0'0,361'1] local-lis/les=358/359 n=1 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 crt=361'1 lcod 0'0 mlcod 0'0 active+clean]  EC sync read for 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head result=0
remote/trial074/log/ceph-osd.4.log.gz:11659223: 2026-11-26T05:39:53.203+0000 7f600d3576c0 10 osd.4 pg_epoch: 361 pg[33.0s2( v 361'1 (0'0,361'1] local-lis/les=358/359 n=1 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] do_osd_op 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head [delete]
</pre>

_Analyzed by the qa_triage tool, with an AI analysis that a person checked before filing it._

Seen in 1 job of skanta-2026-11-26_03:45:45-rados-wip-bharath21-testing-20261126.005219-main-distro-default-trial:
* https://pulpito.ceph.com/skanta-2026-11-26_03:45:45-rados-wip-bharath21-testing-20261126.005219-main-distro-default-trial/793453/

Failure: @"2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head" in cluster log@

What the analysis found:

The sdk.test_coverage_replay CLS call on a FastEC pool did its sync_read through ECBackend::objects_read_sync, which asks every shard for the data (redundant reads, do_redundant_reads: 1). Shard 0 on osd.2 answered first, so the read finished with result=0 and the call went on to its [delete]. The sub-read sent to the primary's own shard (osd.4, via loopback) ran after the delete had been applied locally. Bluestore returned @-2@, and ECBackend::handle_sub_read sent it to the cluster log as [ERR]. It only suppresses a harmless ENOENT when the pool has fast_read set, which this pool does not. The data was never lost and the read result was not needed. The test passed, but the job failed on the unignored cluster-log [ERR]. The old tree sentence blamed a reordering of the read and the delete. The logs show the read had already completed, and only an extra, unneeded sub-read came late. The verdict 'new' was right, since no record or tracker issue covers this: searches of the tracker and PRs found only the unrelated #19920 and #57757. No PR under test touches OSD, EC or cls code.

How to check it:
1. The failure reason. Open teuthology.log at line 20231 and search for 'Checking cluster log for badness'. The workunit itself passed. The job failed only because the teardown scan of the cluster log found one [ERR] line from osd.4 that the suite does not ignore.

<pre>teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head@
</pre>

2. Where osd.4 logged it. In daemon-log.txt (the osd.4 log, around 05:39:53.204) search for @handle_sub_read: Error -2@. The error comes from a sub-read the primary sent to its own shard: bluestore returned @-2@ for the head object, and handle_sub_read then logged it to the cluster log.
<pre>
   remote/trial074/log/ceph-osd.4.log.gz:11659336: 2026-11-26T05:39:53.204+0000 7f601135f6c0 10 bluestore(/var/lib/ceph/osd/ceph-4) read 33.0s2_head 2#33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head# 0x0~1000 = -2
   remote/trial074/log/ceph-osd.4.log.gz:11659341: 2026-11-26T05:39:53.204+0000 7f601135f6c0 5 osd.4 pg_epoch: 361 pg[33.0s2( v 361'2 (0'0,361'2] local-lis/les=358/359 n=0 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 pct=361'1 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] handle_sub_read: Error -2 reading 33:1a7ece23:Tes...
</pre>

3. The CLS call's read had already succeeded. In daemon-log.txt, go back from the error to the 'do_osd_op  sync_read 0~4' line and the 'get_min_avail_to_read_shards' line just before it. The sync_read was issued with do_redundant_reads: 1, so it went to shard 0 on osd.2 and to osd.4's own shard. Osd.2's reply completed the read first, with result=0, so the call carried on.

<pre>
   remote/trial074/log/ceph-osd.4.log.gz:11659039: 2026-11-26T05:32:57.883+0000 7f6010b5e6c0 20 osd.4 pg_epoch: 46 pg[4.1s0( v 46'1 (0'0,46'1] local-lis/les=43/44 n=1 ec=42/42 lis/c=43/0 les/c/f=44/0/0 sis=43) [4,NONE,6]p4(0) r=0 lpr=43 pi=[42,43)/0 crt=46'1 lcod 0'0 mlcod 0'0 active+undersized+degraded mbc={}] get_min_avail_to_read_shards for_recov...
   remote/trial074/log/ceph-osd.4.log.gz:11659213: 2026-11-26T05:39:53.203+0000 7f600d3576c0 20 osd.4 pg_epoch: 361 pg[33.0s2( v 361'1 (0'0,361'1] local-lis/les=358/359 n=1 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] EC sync read for 33:1a7ece23:TestSDKCoverageReplay%2fFastE...
</pre>

4. The call deleted the object before the loopback sub-read ran. In daemon-log.txt search for '[delete]', then follow the MOSDECSubOpRead sent to 33.0s2 itself. Right after the read the CLS method deletes the object, and the local EC sub-write is applied (op_coll_move_rename). Only then is the queued sub-read to the same OSD dequeued, and it finds nothing.
<pre>
remote/trial074/log/ceph-osd.4.log.gz:11659223: 2026-11-26T05:39:53.203+0000 7f600d3576c0 10 osd.4 pg_epoch: 361 pg[33.0s2( v 361'1 (0'0,361'1] local-lis/les=358/359 n=1 ec=356/356 lis/c=358/358 les/c/f=359/359/0 sis=358) [2,6,4]p4(2) r=2 lpr=358 crt=361'1 lcod 0'0 mlcod 0'0 active+clean] do_osd_op 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_17956...
</pre>

5. Why it was logged as an error. Open source/src/osd/ECBackend.cc and read ECBackend::handle_sub_read (about line 521), then ECBackend::objects_read_sync (about line 1244). The code treats an ENOENT from a read that crossed paths with an update as harmless, but only when the pool has fast_read set. objects_read_sync forces redundant reads for its own reasons, so the pool flag is not set and the harmless ENOENT goes to the cluster log.
<pre>
   source/src/osd/ECBackend.cc:541: if (r == -ENOENT && get_parent()->get_pool().fast_read) {
   source/src/osd/ECBackend.cc:1270: objects_read_async(hoid, object_size, to_read, on_finish, true);
</pre>
6. Is it a known problem or a PR's doing?. Check under-test.txt and the tracker search results in requested/. The PRs under test change the messenger, the mgr and the mon, not OSD, EC or cls code. The tracker search found no issue for it (only the unrelated #19920 and #57757), so the job stays new and a person should file a product issue. An earlier job, jenkins-build-2026-11-12_06:06:01-rados-main-distro-debug-trial/751864, failed the same way on main.
   under-test.txt:4: PR #73081 (332f445bba6): src/mon/OSDMonitor.cc, src/test/mon/test_osd_monitor.cc

What qa_triage's checks found:

<pre>
1. What went wrong first? cluster-log: the cluster log has an error or warning that the job does not ignore: "2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head" in cluster log
   teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
2. What did the cluster log report, and which daemon? message: osd.4 logged [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
   teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
3. Why did the daemon log an error reading the object? fastec-read-enoent: osd.4 logged Error -2 (ENOENT) reading the object during TestSDKCoverageReplay on a FastEC pool: the EC-optimized CLS CALL coroutine issues a sync_read before cls_cxx_remove, but the OSD applies the delete EC sub-write locally before the earlier sync_read EC sub-read arrives at the primary shard, so bluestore returns -2 (ENOENT) — a product bug where reads and writes in an EC-optimized CLS CALL are reordered
   remote/trial074/log/ceph-osd.4.log.gz:56808: 2026-11-26T05:32:57.882+0000 7f600cb566c0 20 osd.4 pg_epoch: 46 pg[4.1s0( empty local-lis/les=43/44 n=0 ec=42/42 lis/c=43/0 les/c/f=44/0/0 sis=43) [4,NONE,6]p4(0) r=0 lpr=43 pi=[42,43)/0 crt=0'0 mlcod 0'0 active+undersized mbc={}] do_op: spawning a coroutine for EC optimized CALL op
Conclusive: cluster-log/message/fastec-read-enoent.
Facts: task=; level=ERR; message=Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head; reporter=osd.4
</pre>

The lines that show it:

<pre>
teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
teuthology.log:1309309: 2026-11-26T05:42:06.617 INFO:teuthology.orchestra.run.trial065.stdout:2026-11-26T05:39:53.204872+0000 osd.4 (osd.4) 3 : cluster [ERR] Error -2 reading object 33:1a7ece23:TestSDKCoverageReplay%2fFastEC_1795671593201466112::myobject:head
remote/trial074/log/ceph-osd.4.log.gz:56808: 2026-11-26T05:32:57.882+0000 7f600cb566c0 20 osd.4 pg_epoch: 46 pg[4.1s0( empty local-lis/les=43/44 n=0 ec=42/42 lis/c=43/0 les/c/f=44/0/0 sis=43) [4,NONE,6]p4(0) r=0 lpr=43 pi=[42,43)/0 crt=0'0 mlcod 0'0 active+undersized mbc={}] do_op: spawning a coroutine for EC optimized CALL op
</pre>

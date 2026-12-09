_Analyzed by the qa_triage tool, with an AI analysis that a person checked before filing it._

Seen in 2 jobs of jayaprakash-2026-11-19_17:04:34-rados-wip-jaya-bs-testing2-18-11-2026-distro-default-trial:
* https://pulpito.ceph.com/jayaprakash-2026-11-19_17:04:34-rados-wip-jaya-bs-testing2-18-11-2026-distro-default-trial/773790/
* https://pulpito.ceph.com/jayaprakash-2026-11-19_17:04:34-rados-wip-jaya-bs-testing2-18-11-2026-distro-default-trial/773863/

<pre>
description: rados/thrash-erasure-code/{ceph clusters/fixed-4 erasure-code/{ec_optimizations/on/{balance_reads/balance_reads_on
    num_zones/2/{2 profile/jerasure-k=2-m=1} on} fast/normal} mon_election/connectivity
    msgr-failures/few objectstore/{bluestore/{alloc$/{hybrid} base mem$/{low} onode-segment$/{1M}
    write$/{v1/{compr$/{no$/{no}} v1}}}} pool-migration$/{enabled} rados recovery-overrides/{default}
    supported-random-distro/{rocky_10} thrashers/morepggrow thrashosds-health workloads/rados-snaps-overwrites}
</pre>

Failure: The WatchDog barked due to Thrasher OSDThrasher threw exception timed out waiting for admin_socket to appear after osd.3 restart

What qa_triage's checks found:

<pre>
1. What went wrong first? crash: osd.3 crashed at 23:10:29, before the job failed
   teuthology.log:151827: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: 425: FAILED ceph_assert(m)
   teuthology.log:584788: 2026-11-19T23:15:44.960 DEBUG:tasks.rados:Stopping ceph-test-rados-ceph due to exception The WatchDog barked due to Thrasher OSDThrasher threw exception timed out waiting for admin_socket to appear after osd.3 restart
2. Which process crashed, and how? assert: osd.3 on trial151 at 23:10:29: FAILED ceph_assert(m) at osd/PrimaryLogPG.h:425 in virtual const pg_missing_const_i& PrimaryLogPG::get_shard_missing(pg_shard_t) const
   teuthology.log:151826: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: In function 'virtual const pg_missing_const_i& PrimaryLogPG::get_shard_missing(pg_shard_t) const' thread 7fc46c2c46c0 time 2026-11-19T23:10:29.233909+0000
   teuthology.log:151827: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: 425: FAILED ceph_assert(m)
   teuthology.log:151830: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr: 2: (ECCommon::ReadPipeline::select_shards_for_read(hobject_t const&, bitset_set<128ul, shard_id_t> const&, bool, bool, std::optional<std::set<pg_shard_t, std::less<pg_shard_t>, std::allocator<pg_shard_t> > > const&)+0x1ed) [0x562322bbd06
   teuthology.log:151831: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr: 3: (ECCommon::ReadPipeline::get_min_avail_to_read_shards(hobject_t const&, bool, bool, ECCommon::read_request_t&, std::optional<std::set<pg_shard_t, std::less<pg_shard_t>, std::allocator<pg_shard_t> > > const&)+0x16d) [0x562322bd08fd]
   teuthology.log:151832: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr: 4: (ECCommon::ReadPipeline::objects_read_and_reconstruct(std::map<hobject_t, std::__cxx11::list<ec_align_t, std::allocator<ec_align_t> >, std::less<hobject_t>, std::allocator<std::pair<hobject_t const, std::__cxx11::list<ec_align_t, std:
3. Is the assert one that tells problems apart by itself? specific: "FAILED ceph_assert(m)" in osd/PrimaryLogPG.h names the check that failed
   teuthology.log:151827: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: 425: FAILED ceph_assert(m)
Conclusive: crash/assert/specific.
Facts: task=print; source=osd/PrimaryLogPG.h; line=425; message=FAILED ceph_assert(m); function=virtual const pg_missing_const_i& PrimaryLogPG::get_shard_missing(pg_shard_t) const; frames=ECCommon::ReadPipeline::select_shards_for_read(hobject_t const&, bitset_set<128ul, shard_id_t> const&, bool, bool, std::optional<std::set<pg_shard_t, std::less<pg_shard_t>, std::allocator<pg_shard_t> > > const&) < ECCommon::ReadPipeline::get_min_avail_to_read_shards(hobject_t const&, bool, bool, ECC; daemon=osd.3; daemon_type=osd; host=trial151; top=ECCommon::ReadPipeline::select_shards_for_read < ECCommon::ReadPipeline::get_min_avail_to_read_shards < ECCommon::ReadPipeline::objects_read_and_reconstruct < ECBackend::objects_read_async < PrimaryLogPG::OpContext::start_async_reads; function_name=PrimaryLogPG::get_shard_missing; caller=ECCommon::ReadPipeline::select_shards_for_read; log=remote/trial151/log/ceph-osd.3.log.gz; thread_name=tp_osd_tp; before=osd.3 pg_epoch: pg[3.14s3( v '22 (0'0,'22] local-lis/les=/ n=2 ec=65/54 lis/c=/67 les/c/f=/68/0 sis=) [14,NONE,15,3,7,0]...
</pre>

The lines that show it:

<pre>
teuthology.log:151827: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: 425: FAILED ceph_assert(m)
teuthology.log:584788: 2026-11-19T23:15:44.960 DEBUG:tasks.rados:Stopping ceph-test-rados-ceph due to exception The WatchDog barked due to Thrasher OSDThrasher threw exception timed out waiting for admin_socket to appear after osd.3 restart
teuthology.log:151826: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: In function 'virtual const pg_missing_const_i& PrimaryLogPG::get_shard_missing(pg_shard_t) const' thread 7fc46c2c46c0 time 2026-11-19T23:10:29.233909+0000
teuthology.log:151827: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: 425: FAILED ceph_assert(m)
teuthology.log:151830: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr: 2: (ECCommon::ReadPipeline::select_shards_for_read(hobject_t const&, bitset_set<128ul, shard_id_t> const&, bool, bool, std::optional<std::set<pg_shard_t, std::less<pg_shard_t>, std::allocator<pg_shard_t> > > const&)+0x1ed) [0x562322bbd06d]
teuthology.log:151831: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr: 3: (ECCommon::ReadPipeline::get_min_avail_to_read_shards(hobject_t const&, bool, bool, ECCommon::read_request_t&, std::optional<std::set<pg_shard_t, std::less<pg_shard_t>, std::allocator<pg_shard_t> > > const&)+0x16d) [0x562322bd08fd]
teuthology.log:151832: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr: 4: (ECCommon::ReadPipeline::objects_read_and_reconstruct(std::map<hobject_t, std::__cxx11::list<ec_align_t, std::allocator<ec_align_t> >, std::less<hobject_t>, std::allocator<std::pair<hobject_t const, std::__cxx11::list<ec_align_t, std::allocator<ec_align_t> > > > > const&, bool, unsigned long, std::unique_ptr<GenContext<std::map<hobject_t, ECCommon::ec_extent_t, std::less<hobject_t>, std::allocator<std::pair<hobject_t const, ECCommon::ec_extent_t> > >&&>, std::default_delete<GenContext<std::map<hobject_t, ECCommon::ec_extent_t, std::less<hobject_t>, std::allocator<std::pair<hobject_t const, ECCommon::ec_extent_t> > >&&> > >&&)+0x7a5) [0x562322be6fe5]
teuthology.log:151827: 2026-11-19T23:10:29.276 INFO:tasks.ceph.osd.3.trial151.stderr:/ceph/rpmbuild/BUILD/ceph-22.0.0-1071-ge97b61bc/src/osd/PrimaryLogPG.h: 425: FAILED ceph_assert(m)
</pre>

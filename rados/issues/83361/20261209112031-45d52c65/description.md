/a/skanta-2026-11-15_00:27:24-rados-wip-bharath8-testing-20261114.052149-main-distro-default-trial/766160

Test is dedup + balanced reads enabled using rados_replica_read_policy:

  description: rados/singleton/{all/deduptool balance_reads/balance_reads_on mon_election/connectivity ...

The workunit rados/test_dedup_tool.sh fails in test_dedup_memory_limit(), after dumping the chunk references for the chunk object and finding none:

<pre>
2026-11-15T02:49:53.270 INFO:tasks.workunit.client.0.trial182.stderr:++ echo There hiHI
2026-11-15T02:49:53.271 INFO:tasks.workunit.client.0.trial182.stderr:+ CHUNK_OID_1=881f34c3656ea0ac66159871d5e6a34fa53d4d81
2026-11-15T02:49:53.274 INFO:tasks.workunit.client.0.trial182.stderr:++ /usr/bin/ceph-dedup-tool --op dump-chunk-refs --chunk-pool dedup_chunk_pool --object 881f34c3656ea0ac66159871d5e6a34fa53d4d81
2026-11-15T02:49:53.274 INFO:tasks.workunit.client.0.trial182.stderr:++ grep foo
2026-11-15T02:49:53.294 INFO:tasks.workunit.client.0.trial182.stderr:+ RESULT=
2026-11-15T02:49:53.294 INFO:tasks.workunit.client.0.trial182.stderr:+ '[' -z '' ']'
2026-11-15T02:49:53.294 INFO:tasks.workunit.client.0.trial182.stderr:+ /usr/bin/ceph osd pool delete dedup_pool dedup_pool --yes-i-really-really-mean-it
2026-11-15T02:49:54.610 INFO:tasks.workunit.client.0.trial182.stderr:+ die 'There is no expected chunk object'
2026-11-15T02:49:54.611 INFO:tasks.workunit.client.0.trial182.stdout:There is no expected chunk object
2026-11-15T02:49:54.611 DEBUG:teuthology.orchestra.run:got remote process result: 1
</pre>

h3. Cause

The chunk object is written to dedup_chunk_pool, but every set-chunk the dedup daemon then sends to dedup_pool is rejected by the OSD with EINVAL, so no cas.chunk_get_ref is ever sent and the chunk never gets a reference. The OSD logs (osd.0, osd.1, osd.2) show, for each of the 10 set-chunk ops and the following tier-evict ops:

<pre>
2026-11-15T02:49:36.206 osd.0 4 osd.0 pg_epoch: 85 pg[10.5( ... ) [2,0] r=1 ...] do_op_impl: rebalance or localized reads with rwordered not allowed osd_op(client.4785.0:30 10.5 10:b68d252b:::foo_2:head [set-chunk in=102b] snapc 0=[] ondisk+read+balance_reads+known_if_redirected+supports_pool_eio e85)
</pre>

The check is in PrimaryLogPG::do_op():

<pre>
  // check for op with rwordered and rebalance or localize reads
  if (m->has_flag(CEPH_OSD_FLAGS_DIRECT_READ) && op->rwordered()) {
    dout(4) << __func__ << ": rebalance or localized reads with rwordered not allowed "
       << *m << dendl;
    osd->reply_op_error(op, -EINVAL);
    return;
  }
</pre>

h3. Why the existing fix does not cover this

The job config has rados_replica_read_policy: balance. PR #69047 (52c64257587, "osdc: Clear balanced and localized read flags for tiered and dedup pools in _calc_target") is in the tested branch, but it only strips the balance_reads flag when pool_t::allows_nonprimary_reads() is false:

<pre>
  bool allows_nonprimary_reads() const {
    return !is_tier() && !has_tiers() && (get_dedup_tier() <= 0);
  }
</pre>

That requires "osd pool set <pool> dedup_tier <chunk_pool>" to have been run. The other dedup tests (e.g. test_sample_dedup) do this, and in the same job their set-chunk ops go out without balance_reads (flags ondisk+read+known_if_redirected+supports_pool_eio) and are accepted. test_dedup_memory_limit() never sets dedup_tier on the pool - it only creates the two pools and runs ceph-dedup-daemon - so allows_nonprimary_reads() returns true, balance_reads stays set, and every set-chunk is rejected.

h3. Why nothing reports an error

SampleDedupWorkerThread::do_chunk_dedup() (src/tools/ceph_dedup/ceph_dedup_daemon.cc) returns the result of io_ctx.operate(), but the caller try_dedup_and_accumulate_result() ignores it. The daemon logs "run_crawling_daemon: done" and exits 0, so the first visible symptom is the test's own "There is no expected chunk object" assertion.

h3. Possible fixes

* Test: in test_dedup_memory_limit(), set dedup_tier (and the chunk algorithm / chunk size, as test_sample_dedup does) on the pool before running the daemon, so #69047 applies.
* ceph-dedup-daemon: check and log the return value of io_ctx.operate() in do_chunk_dedup() so this kind of failure is reported by the daemon.

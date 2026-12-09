According to https://jenkins.ceph.com/job/ceph-pull-requests-arm64/50792/consoleFull
<pre>
[       OK ] mempool.btree_map_test (1 ms)
[ RUN      ] mempool.check_shard_select
/home/jenkins-build/build/workspace/ceph-pull-requests-arm64/src/test/test_mempool.cc:433: Failure
Expected: (missed) < (mempool::num_shards / 2), actual: 28 vs 16
[  FAILED  ] mempool.check_shard_select (248 ms)
[----------] 16 tests from mempool (256 ms total)
</pre>
With ubuntu jammy aarch64 pagesize=4k

3200 threads only map to 4 shards, exits a very serious conflict here.

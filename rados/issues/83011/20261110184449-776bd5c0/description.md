<pre>
In src/test/librados/test.cc and test_cxx.cc (since 1f95daac471), when create_ec_pool() or
create_ec_pool_pp() cannot set allow_ec_optimizations on the pool it created, the error path shuts the
cluster down and then sends another mon command on it:
- C: destroy_one_pool() calls rados_shutdown(), which deletes the RadosClient. destroy_ec_profile() then
  uses the freed handle, and rados_shutdown() runs a second time.
- C++: destroy_one_ec_pool_pp() shuts the cluster down, which sets its client to NULL.
  destroy_ec_profile_pp() then calls mon_command through the null client.
The pool delete on that path also fails with ENOENT, because the client's osdmap does not have the new
pool yet, so the pool is left behind. Most other error paths of create_ec_pool() and create_ec_pool_pp()
also shut down a cluster that the caller (RadosTestEC::SetUpTestCase, RadosTestECPP::SetUpTestCase and
TearDown) keeps using.

Seen in https://pulpito.ceph.com/lflores-2026-11-10_03:03:20-rados-wip-lflores-testing-3-2026-11-09-2115-distro-default-gibba/
(main + https://github.com/ceph/ceph/pull/69112). In jobs 738433 (api_aio) and 738574 (api_aio,
api_io_pp, api_watch_notify) the test binaries segfaulted right after "librados: shutdown". There the
set failed with ENOENT because of https://tracker.ceph.com/issues/82290.

Reproduced on main 3c026fd31d6 with one mon whose osd_pool_default_erasure_code_profile is jerasure
cauchy_good, so the set fails with EINVAL. ceph_test_rados_api_io_pp segfaults in
RadosClient::mon_command (this=0x0) called from create_ec_pool_pp (test_cxx.cc:192). Under valgrind,
api_aio and api_watch_notify read a RadosClient that rados_shutdown() freed in destroy_one_pool()
(test.cc:164).
</pre>
Raised by Claude Code (https://claude.com/claude-code).

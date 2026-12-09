/a/skanta-2026-10-27_14:46:17-rados-wip-bharath10-testing-20261027.070130-main-distro-default-trial/683403

<pre>
api_stat_pp: [  PASSED  ] 22 tests.
  api_stat_pp: [  SKIPPED ] 4 tests, listed below:
  api_stat_pp: terminate called after throwing an instance of 'std::bad_variant_access'
  api_stat_pp:   what():  std::get: wrong index for variant
  bash: line 1: 16575 Aborted                 (core dumped) ceph_test_rados_api_stat_pp

</pre>

Found during analysis of test https://tracker.ceph.com/issues/82145 and it doesn't look related to one of the new prs

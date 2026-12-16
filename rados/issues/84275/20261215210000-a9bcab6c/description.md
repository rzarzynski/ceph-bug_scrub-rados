Tracker written by Bob.

In multi-monitor deployments, librados test suites using RadosTestEC / create_ec_pool (such as ceph_test_rados_api_stat) can fail during SetUpTestCase with:

  Expected equality of these values:
    ""
    create_ec_pool(pool_name_default, &s_cluster)
      Which is: "rados_mon_command osd pool create failed with error -2"

Log / Teuthology Run:
/a/skanta-2026-11-26_03:45:45-rados-wip-bharath21-testing-20261126.005219-main-distro-default-trial/793284

Root Cause:
`create_ec_pool()` in `src/test/librados/test.cc` calls `destroy_ec_profile_and_rule()` (which issues `osd erasure-code-profile rm <profile>`) immediately followed by `osd erasure-code-profile set <profile>`.

When commands are routed through different monitors or forwarded to the leader, the `erasure-code-profile rm` command can arrive at the leader monitor after `erasure-code-profile set` has already been prepared into pending changes:

<pre>
2026-11-26T04:29:43.766324+0000 7f4fecc3f640  1 mon.a@0(leader).osd e27 prepare_command osd erasure-code-profile set testprofile-...
2026-11-26T04:29:43.766349+0000 7f4fecc3f640  1 mon.a@0(leader).osd e27 prepare_command osd erasure-code-profile rm testprofile-...: creation canceled
</pre>

The profile is removed from pending changes and is never committed. When `osd pool create` is processed in the next epoch, OSDMonitor returns -ENOENT (-2) because the erasure code profile does not exist.

Suggested Fix:
In `src/test/librados/test.cc:create_ec_pool`, ensure profile/rule cleanup is either synchronized or profile names are uniquely generated per test invocation without immediately preceding cleanup commands racing on the same profile name.

h2. Description

h3. Summary

`rados/upgrade/parallel` installs squid, upgrades the cluster to the branch under test, then runs the `rados_api` workunits from squid (`CEPH_REF=squid`). The squid `ceph_test_cls_refcount` binary now contains tests for `obj_refcount::wildcard_owner`. If the OSDs were upgraded to a build without that change, three `TestClsRefcount.*` tests fail. This is a version skew between the squid test and the upgraded build. It is not an OSD or upgrade fault.

The squid `ceph-test` package is 19.2.7-337-g69592810 (squid HEAD, 2026-11-16). It includes:
- `cdade6aaf74` cls/refcount: track the owner of the wildcard reference
- `c1e0d768bfb` test/cls_refcount: test wildcard ownership and repeated puts

These are the squid backports of main commits `f8a9593d696` and `cf536feb061` (both 2026-09-29). The umbrella branch didn't have backports of these commits, so was `obj_refcount` at version 2 with `retired_refs` but no `wildcard_owner`.

I believe this issue is caused by the fact that the squid backport (squid #81866/PR 72825) of issue https://tracker.ceph.com/issues/81312 was merged before the umbrella backport (umbrella #81864/PR 72821). My assumption is that the same issue will be present in tentacle, until the tentacle backport (tentacle #81868/PR 72824) is merged too, but this hasn't been tested.

This issue should be resolved when all of the backports for https://tracker.ceph.com/issues/81312 have been merged.

h3. Jobs that hit this

Both of these run from `skanta-2026-11-21_04:34:59-rados-wip-bharath32-testing-20261121.005100-umbrella-distro-default-trial`:

| Job | Description |
| 775926 | `rados/upgrade/parallel/{0-random-distro$/{ubuntu_22.04} 0-start 1-tasks mon_election/classic overrides/{upgrade_ignorelist_health} upgrade-sequence workload/{ec-rados-default rados_api rados_loadgenbig rbd_import_export test_rbd_api test_rbd_python}}` |
| 776083 | `rados/upgrade/parallel/{0-random-distro$/{ubuntu_22.04} 0-start 1-tasks mon_election/connectivity overrides/{upgrade_ignorelist_health} upgrade-sequence workload/{ec-rados-default rados_api rados_loadgenbig rbd_import_export test_rbd_api test_rbd_python}}` |

Expected to hit it too (not verified):
- Other `rados/upgrade/parallel` variants that include the `rados_api` workload, which runs `cls/test_cls_refcount.sh`.
- Any suite that runs squid's `qa/workunits/cls` or `ceph_test_cls_refcount` against an OSD build older than `f8a9593d696`.

Branch under test: `wip-bharath32-testing-20261121.005100-umbrella` @ `bad7abd7700c61bf465b5ecb0275eb46e4dbb3ad`, whose main merge-base is `64c25741846` (2026-06-10).

h3. Diagnostic log lines

`teuthology.log` shows the following.

Failure reason (`summary.yaml`):
<pre>
Command failed (workunit test cls/test_cls_refcount.sh) on trial043 with status 1: '... CEPH_REF=squid ... qa/workunits/cls/test_cls_refcount.sh'
</pre>

The test binary comes from the squid package, not the build under test:
<pre>
Pulling from https://3.chacra.ceph.com/r/ceph/squid/69592810fff0235afc7f76a1a8f55421d0b3aa70/ubuntu/jammy/flavors/default/
Preparing to unpack .../087-ceph-test_19.2.7-337-g69592810-1jammy_amd64.deb ...
</pre>

The key assertion output:
<pre>
[ RUN      ] TestClsRefcount.owned_wildcard
./src/test/cls_refcount/test_cls_refcount.cc:63: Failure
Expected equality of these values:
  retired
    Which is: {}
  actual.retired_refs
    Which is: { "copy", "copy2" }
./src/test/cls_refcount/test_cls_refcount.cc:64: Failure
Expected equality of these values:
  owner
    Which is: "source"
  actual.wildcard_owner
    Which is: ""
[  FAILED  ] TestClsRefcount.owned_wildcard
</pre>

The final summary:
<pre>
[  PASSED  ] 12 tests.
[  FAILED  ] 3 tests, listed below:
[  FAILED  ] TestClsRefcount.owned_wildcard
[  FAILED  ] TestClsRefcount.retired_tags_dropped
[  FAILED  ] TestClsRefcount.retired_tags_dropped_without_wildcard
</pre>

Quick signature for scripting:
<pre>
grep -E "FAILED  \] TestClsRefcount\.(owned_wildcard|retired_tags_dropped)" teuthology.log
grep -E "actual\.wildcard_owner" teuthology.log
</pre>

What distinguishes this from a real OSD or refcount bug:
- The cluster was healthy: 8 OSDs up and in, all PGs `active+clean`.
- The other `cls_refcount` tests pass, including `wildcard_without_owner`.
- `retired_refs` is populated and `wildcard_owner` is empty, which is what an OSD without the owner change produces.
- The failures are identical in both jobs.

h3. How to reproduce

1. Check out a branch whose `src/cls/refcount` lacks `f8a9593d696`, for example the umbrella SHA above:
<pre>
   git show bad7abd7700c:src/cls/refcount/cls_refcount_ops.h | grep -c wildcard_owner   # -> 0
</pre>
2. Schedule the suite with the broken branch:
<pre>
   teuthology-suite -s rados/upgrade/parallel -c <branch-lacking-f8a9593d696> -m trial \
     --filter "rados_api"
</pre>
3. Or reproduce manually. On a cluster whose OSDs run a build without `wildcard_owner`, install squid `ceph-test` ≥ 19.2.7-337 (a build that includes `c1e0d768bfb`) and run:
<pre>
   ceph_test_cls_refcount --gtest_filter='TestClsRefcount.*'
</pre>
   Expect 3 failures and 1 pass (`wildcard_without_owner`).

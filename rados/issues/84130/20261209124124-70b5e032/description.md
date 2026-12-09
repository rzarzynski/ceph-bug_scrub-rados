/a/skanta-2026-11-26_06:23:16-rados-wip-bharath37-testing-20261125.115806-main-distro-default-trial/795441

*Description:*
rados/verify/{ceph clusters/fixed-2 d-thrash/default/{default thrashosds-health} mon_election/classic msgr-failures/few msgr/async-v2only objectstore/{bluestore/{alloc$/{bitmap} base mem$/{normal-2} onode-segment$/{512K-onoff} write$/{v1/{compr$/{no$/{no}} v1}}}} rados read-affinity/default rpm_latest tasks/rados_cls_all validater/lockdep}

*Failure*

qa/workunits/cls/test_cls_lock.sh: of all the test cases, only @TestClsLock.TestExclusiveEphemeralStealEphemeral/FastEC@ failed (Replicated passed).

<pre>
[ RUN      ] TestClsLock.TestExclusiveEphemeralStealEphemeral/FastEC
src/test/cls_lock/test_cls_lock.cc:463: Failure
Expected equality of these values:
  0
  l2.unlock(&ioctx, oid1)
    Which is: -2
[  FAILED  ] TestClsLock.TestExclusiveEphemeralStealEphemeral/FastEC, where GetParam() = 4-byte object <01-00 00-00> (7635 ms)

</pre>
The test takes a 3 s @lock_exclusive_ephemeral@ as @l2@ , sleeps 1 s, and expects @unlock()@ to return 0 but it got @-ENOENT@ .

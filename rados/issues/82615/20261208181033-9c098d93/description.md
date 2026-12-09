h2. **Job Details**

* **Job ID**: @684876@
* **Full Run ID**: @skanta-2026-10-28_03:11:19-rados-wip-bharath14-testing-20261027.071324-main-distro-default-trial/684876@
* **Suite / Workload**: @rados/standalone/{supported-random-distro/{rocky_10} workloads/erasure-code}@
* **Test Script**: @qa/standalone/erasure-code/test-erasure-eio.sh@
* **Target Subtest**: @TEST_ec_direct_read_eio@

---

h2. **Description**

In @qa/standalone/erasure-code/test-erasure-eio.sh@, the @TEST_ec_direct_read_eio@ subtest creates an erasure-coded pool (@pool-jerasure@), enables EC optimizations (@ceph osd pool set pool-jerasure allow_ec_optimizations true@), injects an EIO error on an object shard via @injectdataerr@, and executes a balanced client read (@rados --rados-replica-read-policy=balance ... get obj-direct-read ...@).

The test asserts that the non-primary replica OSD (@osd.1@) logs:

<pre><code>grep -q 'not primary or EC direct, failing op with EAGAIN' td/test-erasure-eio/osd.1.log
</code></pre>

However, if the client read request reaches @osd.1@ before the primary OSD (@osd.2@) completes its post-peering readability lease renewal (@RenewLease@ / @pg_lease@) for the newly updated OSDMap epoch, @osd.1@ still has @readable_until = 0.000000000s@. Consequently, @PrimaryLogPG::do_op()@ rejects the client direct read early in @check_laggy@ with @-EAGAIN@ (@-11 Resource temporarily unavailable@) before execution ever reaches the EC direct read logic that produces the expected log message. This causes the test assertion in line 400 to fail.

---

h2. **Key Log Lines**

h3. 1. Teuthology Workunit Failure (@test-erasure-eio.sh@)

<pre><code>2026-10-28T06:17:11.241 INFO:tasks.workunit.client.0.trial175.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/erasure-code/test-erasure-eio.sh:397: TEST_ec_direct_read_eio:  rados --rados-replica-read-policy=balance --pool pool-jerasure get obj-direct-read td/test-erasure-eio/COPY
2026-10-28T06:17:11.259 INFO:tasks.workunit.client.0.trial175.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/erasure-code/test-erasure-eio.sh:399: TEST_ec_direct_read_eio:  cmp td/test-erasure-eio/ORIGINAL td/test-erasure-eio/COPY
2026-10-28T06:17:11.264 INFO:tasks.workunit.client.0.trial175.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/erasure-code/test-erasure-eio.sh:400: TEST_ec_direct_read_eio:  grep -q 'not primary or EC direct, failing op with EAGAIN' td/test-erasure-eio/osd.1.log
2026-10-28T06:17:11.266 INFO:tasks.workunit.client.0.trial175.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/erasure-code/test-erasure-eio.sh:401: TEST_ec_direct_read_eio:  return 1
</code></pre>

h3. 2. Replica OSD Log ([`osd.1.log`](remote/trial175/log/osd.1.log:18250))

<pre><code>2026-10-28T06:17:11.256+0000 7f826be216c0  1 -- [v2:127.0.0.1:6810/1351117183,v1:127.0.0.1:6811/1351117183] <== client.4207 127.0.0.1:0/1001032258 1 ==== osd_op(client.4207.0:3 2.0s1 2.59004a72 (undecoded) ondisk+read+known_if_redirected+supports_pool_eio+ec_direct_read+???+??? e27) ==== 269+0+0 (crc 0 0 0) 0x55d47860c280 con 0x55d479f8e800
2026-10-28T06:17:11.256+0000 7f824cde36c0 20 osd.1 pg_epoch: 27 pg[2.0s1( v 27'1 (0'0,27'1] local-lis/les=26/27 n=1 ec=23/23 lis/c=26/26 les/c/f=27/27/0 sis=26) [2,1,0]p2(0) r=1 lpr=26 crt=27'1 active mbc={}] do_op: op osd_op(client.4207.0:3 2.0s1 2:4e52009a:::obj-direct-read:head [read 0~4194304,get-internal-versions] snapc 0=[] ondisk+read+known_if_redirected+supports_pool_eio+ec_direct_read+???+??? e27)
2026-10-28T06:17:11.256+0000 7f824cde36c0 10 osd.1 pg_epoch: 27 pg[2.0s1( v 27'1 (0'0,27'1] local-lis/les=26/27 n=1 ec=23/23 lis/c=26/26 les/c/f=27/27/0 sis=26) [2,1,0]p2(0) r=1 lpr=26 crt=27'1 active mbc={}] check_laggy mnow 13.332571030s > readable_until 0.000000000s
2026-10-28T06:17:11.256+0000 7f824cde36c0  1 -- [v2:127.0.0.1:6810/1351117183,v1:127.0.0.1:6811/1351117183] --> 127.0.0.1:0/1001032258 -- osd_op_reply(3 obj-direct-read [read 0~4194304,get-internal-versions] v0'0 uv0 ondisk = -11 ((11) Resource temporarily unavailable)) -- 0x55d479eea6c0 con 0x55d479f8e800
</code></pre>

---

h2. **Conditions to Reproduce**

1. **Pool Creation and Flag Configuration**: Create an EC pool and immediately set @allow_ec_optimizations true@, advancing the OSDMap epoch and resetting peering intervals.
2. **Timing Window**: Issue a @rados --rados-replica-read-policy=balance get ...@ immediately after setting pool options without waiting for active PG lease renewal between primary and replicas.
3. **Trigger**: The client routes the direct read request to non-primary shard @osd.1@. Because @readable_until@ is uninitialized/zero for the new epoch, @check_laggy@ rejects the operation with @-EAGAIN@, bypassing the EC direct read logic and causing the bash @grep@ assertion to fail.

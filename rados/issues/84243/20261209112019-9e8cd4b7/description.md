h3. Summary

`rados/thrash-erasure-code` jobs that combine `workloads/rados-bench` with a wide EC profile (k=8 m=6 here) can fail. radosbench creates a new pool while the thrasher has fewer than k OSDs marked in. The new pool's PGs can never place k shards, so they stay `creating+incomplete` indefinitely. `wait_for_recovery` times out, the daemon watchdog kills the cluster, and the radosbench task then fails with `MaxWhileTries` after 4800s.

This is a QA configuration gap, not an OSD bug. The thrashers in this suite use `min_in: 4`, which is lower than k for several of the profiles the suite now runs.

h3. Details

https://qa-proxy.ceph.com/teuthology/skanta-2026-11-22_04:34:40-rados-wip-bharath20-testing-20261121.130433-main-distro-default-trial/781122/

rados/thrash-erasure-code/{ceph clusters/fixed-4 erasure-code/{ec_optimizations/on/{balance_reads/balance_reads_off num_zones/1/{1 profile/isa-k=8-m=6-technique=cauchy} on} fast/fast} mon_election/connectivity msgr-failures/fastclose objectstore/{bluestore/{alloc$/{stupid} base mem$/{low} onode-segment$/{none} write$/{random/{compr$/{yes$/{lz4}} random}}}} pool-migration$/{none-1} rados recovery-overrides/{more-async-recovery} supported-random-distro/{rocky_10} thrashers/default thrashosds-health workloads/rados-bench}

| Time (UTC) | Event | Where |
|---|---|---|
| 07:25:12 | Last `making progress, resetting timeout` from ceph_manager | teuthology.log:12783379 |
| 07:25:13–15 | radosbench creates `unique_pool_4` (pool 7, 16 PGs, profile isa k=8 m=6, min_size 8) | teuthology.log:12785431, 12793395 |
| 07:25:16 | pgmap: 16 PGs `creating+incomplete`; PG_AVAILABILITY raised | ceph.log:14026, 14027 |
| 07:30 → end | osdmap `16 total, 16 up, 7 in` | ceph.log:14754 onward |
| 07:25:16–07:45:18 | 319 consecutive `no progress seen, keeping timeout for now` | teuthology.log … 13820652 |
| 07:45:18 | `dumping pgs not recovered yet`: exactly 7.0–7.f, all `creating+incomplete`, 0 unfound / degraded / missing | teuthology.log:13820666–13820712 |
| 07:45:19 | `AssertionError: wait_for_recovery: failed before timeout expired` | teuthology.log:13820723 |
| 07:45:21 | `daemon_watchdog: OSDThrasher failed`, cluster killed | teuthology.log:13822839 |
| later | radosbench `MaxWhileTries` (800 tries / 4800s) | teuthology.log:13827226 |

With 7 OSDs in and a 14-shard profile (`crush-failure-domain: osd`), CRUSH can't map even k=8 shards for the new pool. osd.0 logs `For position 4: failed to fill position 4` (remote/trial013/log/ceph-osd.0.log.gz:227810903). The PGs therefore never leave `creating+incomplete`, whatever recovery does.

The cluster reported transient `OBJECT_UNFOUND` earlier in the run (05:59–06:42, peak 18908). It cleared for the last time at 06:42:04 (ceph.log:6899) and never came back. No PG ever entered `recovery_unfound` or `backfill_unfound`, and there are no "unfound and apparently lost" messages. This is not #82013.

h3. Cause

PR #71826 ("qa: restructure erasure code tests with pool-config separation", merged 2026-10-27, `169a0fb3a86`) turned `rados/thrash-erasure-code` into a matrix of `erasure-code/` profiles × workloads:

- Before #71826, k=8 m=6 appeared only in `workloads/ec-rados-plugin=jerasure-k=8-m=6-crush`. That workload creates its pool once, at the start, with all OSDs in. The old `workloads/ec-radosbench.yaml` did not use `use-pool-config`, so its pools used the default narrow profile.
- After #71826, `workloads/rados-bench.yaml` sets `use-pool-config: true`. Each of its five sequential `unique_pool` creations uses the selected profile, which can be `isa-k=8-m=6`, `jerasure-k=8-m=6-crush`, `isa-k=10-m=4` or a k=6 profile. The fifth pool is created more than an hour into thrashing.
- `qa/suites/rados/thrash-erasure-code/thrashers/*.yaml` still set `min_in: 4`. `thrash-erasure-code-big` uses `min_in: 8`, and its `num_zones/2` facet overrides it to 10.

If the thrasher has 7 or fewer OSDs in when a k=8 pool is created, the job fails. The failure is intermittent because it depends on the in-count at pool-creation time. k=10 and k=6 profiles are exposed in the same way.

h3. Claude suggested fix

Keep enough OSDs in for the widest profile a job can select, either:

- give each profile yaml a `thrashosds: min_in` override of at least k+1 (k+m to keep new pools at full width), as `thrash-erasure-code-big/.../num_zones/2/2.yaml` already does; or
- raise `min_in` in `thrash-erasure-code/thrashers/*.yaml` to cover the widest profile in `qa/erasure-code` (k=10 m=4 needs 11; 14 for full width).

With `fixed-4` (16 OSDs), the per-profile override keeps more thrashing for narrow profiles.

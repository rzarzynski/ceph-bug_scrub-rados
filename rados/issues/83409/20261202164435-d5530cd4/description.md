h3. Proposal

Today a cluster has one budget of PGs per OSD (@mon_target_pg_per_osd@) that all pools share, and the autoscaler divides it between pools by their size. I think that is the wrong model. I propose that *every pool gets about 100 PGs per OSD of its own* (per OSD that the pool's CRUSH rule can use), so that one PG holds about 1% of an OSD's share of that pool, whatever the pool's size.

A cluster with P pools then has about 100 x P PGs per OSD. That is far more than we allow today, so the real work is to make a PG, in particular an empty or idle one, cheap enough. I intend to work on that and am filing this to say so and to collect objections early.

h3. Why

The properties we want from PGs depend on a pool's own PG count per OSD, not on the cluster total:

* *Durability and availability.* In a durability model of a 3x replicated HDD pool (160 OSDs, 10 hosts, 2% AFR, host failure domain), changing only the pool's PGs per OSD:

|_. PGs per OSD |_. data per PG |_. expected data loss per year |_. PG downtime per year (min_size 2) |
| 5 | 2.1 TB | 6.8 MB | 1.3 h |
| 20 | 533 GB | 439 KB | 18 min |
| 77 | 133 GB | 171 KB | 8 min |
| 614 | 17 GB | 31 KB | 40 s |

More PGs do make "some PG is lost" more likely per incident, because more distinct OSD sets are in use, but each loss is smaller and recovery of each PG is faster; the expected amount of data lost and the downtime both fall. A pool that gets 5 PGs per OSD out of a shared budget sits at the bad end of this table, and which pool that is depends on what else is in the cluster.

* *Balance.* With CRUSH alone, on 1,200 OSDs the fullest OSD of a pool holds 2.7x its fair share at 5 PGs per OSD (and 13 OSDs hold none of the pool), 1.7x at 20, 1.3x at 82. With upmap balancing to +-1 PG that becomes 1.17x, 1.03x and 1.00x: the granularity of one PG is what limits it.

* *Simplicity.* pg_num becomes a function of the pool's CRUSH rule and the OSD count only. It no longer depends on how full the pool is or on other pools, so target ratios, @bulk@, @pg_num_min@ and most splitting and merging as data grows go away. Pools are sized right from creation and change pg_num only when the cluster grows.

h3. What a PG costs today

First measurement, to see where the work is: main (5f927c81a9c), RelWithDebInfo, vstart with 8 BlueStore OSDs on one host, 3x pools of 256 PGs added until each OSD held ~10,000 PGs. All PGs empty, no client IO, single run on a machine that was busy with other jobs.

|_. PGs per OSD |_. OSD RSS |_. OSD idle CPU |_. OSD CPU per osdmap epoch |_. mgr RSS / idle CPU |_. OSD restart: up to clean |
| 96 | 79 MiB | 0.7% | 3.7 ms | 147 MiB / 0.3% | 8.4 s |
| 960 | 142 MiB | 2.3% | 14 ms | 174 MiB / 0.8% | 8.3 s |
| 2,496 | 227 MiB | 5.6% | 34 ms | 198 MiB / 1.7% | 5.7 s |
| 4,992 | 370 MiB | 10.4% | 79 ms | 265 MiB / 3.7% | 8.3 s |
| 9,984 | 656 MiB | 20.6% | 139 ms | 316 MiB / 10.1% | 8.3 s |

* about 59 KB of OSD memory per empty PG, of which about 16 KB is in mempools;
* about 2% of a core per 1,000 PGs on each OSD while nothing is happening;
* about 14 us of OSD CPU per PG per osdmap epoch;
* restart-to-clean and pool creation did not slow down.

So ten pools would cost each OSD roughly 60 MiB and 2% of a core today. Not measured yet: PGs with data (PG log memory, peering with logs, scrub scheduling, recovery), upmap entries, and the mon and mgr with several hundred thousand PGs (PG map size, stats reports, @pg dump@, balancer, prometheus). Those are next.

h3. What I expect has to change

* per-PG fixed memory and idle CPU in the OSD; per-PG work per osdmap epoch (see #78474);
* the PG log budget is already per OSD (@osd_target_pg_log_entries_per_osd@);
* PG stats: size of the PG map in the mgr and mon, and everything that walks it;
* @mon_max_pg_per_osd@ and @osd_max_pg_per_osd_hard_ratio@, which would refuse this today;
* scrub scheduling with many small PGs;
* the autoscaler: a much smaller job, or none.

h3. Related

* https://github.com/ceph/ceph/pull/70535 (simple autoscaler with effective ratio) also gives each pool an absolute size that other pools do not renormalise, within the shared budget.
* #83289, #75620, https://github.com/ceph/ceph/pull/70981: refinements and enforcement of the shared budget.
* #78474: make per-epoch OSDMap handling cost independent of map size.

Comments welcome, especially on costs of many PGs that are not in the list above.

Assisted-by: Claude-Code-v2.1.330:claude-fable-5-2

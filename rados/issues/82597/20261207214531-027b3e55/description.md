When one or more OSDs exceed the backfillfull (or full) ratio, the backfills that would actually free space on them are not treated specially. These are the backfills of PGs remapped away from those OSDs, whose outgoing or stray copies are only removed once the PG goes clean. They wait in the same FIFO backfill reservation queues as unrelated rebalancing work, often for many hours with @osd_max_backfills=1@. Meanwhile the full OSDs reject incoming backfills (@backfill_toofull@) and keep filling with client writes. Once one of them reaches @full_ratio@, client writes to every pool using it are blocked.

Operators work around this with @ceph pg force-backfill@, which is too blunt (the FORCED priority jumps above degraded and inactive backfills), or with manual upmaps.

h2. Proposal

Boost the backfill reservation priority of a PG when completing its backfill will free space on a backfillfull or full OSD. That is the case when a member of its acting set that is not in its up set, or a stray peer, carries one of these flags; the flags are mutually exclusive, so both are checked.

* *Option:* the boost is additive, set by the new @osd_backfill_drain_full_priority_boost@ (default 21, 0 disables it, runtime-changeable).
* *Clamping:* it is clamped to the upper bound of the PG's priority band, so a boosted backfill never outranks a more degraded PG.
* *Default:* 21 is one more than the 20-point range of the pool @recovery_priority@ setting. Among backfills of the same degradation level, one that drains a full OSD goes first whatever the pool priorities.
* *Queued reservations:* when an OSD to be drained becomes backfillfull or full, queued local reservations are raised in place (@AsyncReserver::update_priority()@). The hook never lowers a priority, which avoids preemption churn around the threshold.

h2. Complementary with "ceph/ceph PR 70985":https://github.com/ceph/ceph/pull/70985

PR 70985 lets the upmap balancer run while PGs are @backfill_toofull@, so it changes _where_ data goes and moves PGs off overfull OSDs. This change decides _in which order_ the OSDs serve the resulting backfills: those that drain a full OSD go first, including the ones the balancer just created.

Each one alone leaves a gap. The balancer's moves still wait behind the whole rebalance queue. The priority boost drains full OSDs fast, but cannot stop them refilling from incoming PGs and client writes. Together they free full OSDs within about an hour, keep them below backfillfull, and nearly eliminate blocked client writes.

h2. Simulation results

The numbers come from a discrete-time simulation of the backfill reservation path of main: AsyncReserver (diff-tested against @src/common/AsyncReserver.h@), the backfill state machines, toofull handling, PG deletion and OSD fullness reporting.

* *Cluster:* 240 HDD OSDs at ~83%, 12 of them hot at 0.90-0.95, then 24 OSDs added. 8,192 PGs, @osd_max_backfills=1@.
* *Runs:* 10 paired seeds per case, 72 h window, values are medians.
* *PR 70985:* modelled as main's count-based upmap balancer plus the toofull override.

Client writes blocked, in hours, with the hot OSDs starting at 0.93-0.95:

|_. Client ingest|_. main|_. main + PR 70985|_. this change|_. this change + PR 70985|
|1%/day|3.3|3.0|0.2|0.2|
|2%/day|11.5|3.3|0.2|0.2|
|4%/day|34.6|13.6|29.7|0.2|
|4%/day, @osd_max_backfills=3@|28.4|1.2|34.2|0.5|

The 0.2 h left is the start of each run, since the fullest OSD begins just over 0.95.

Hours that the hot OSDs spend flagged backfillfull or full (OSD-hours):

|_. Case|_. main|_. main + PR 70985|_. this change|_. this change + PR 70985|
|Expansion, 1%/day|200|104|45|5|
|Expansion, 2%/day|369|151|144|5|
|Critical, 1%/day|382|220|100|9|
|Critical, 2%/day|533|261|263|9|
|Critical, 4%/day|627|388|442|102|
|CRUSH reshuffle, 1%/day|582|30|580|14|

Compared with PR 70985 alone, both together reduced hot-OSD backfillfull hours in 10 of 10 seeds in every case. They reduced blocked writes in 10 of 10 seeds at 1, 2 and 4%/day, and in 8 of 10 at 4%/day with @osd_max_backfills=3@.

Cost: a boosted reservation can preempt a running backfill of the same band. This produced 30-80 remote revocations per 72 h, where main has none. The preempted backfill keeps its progress (@last_backfill@).

See the attached figures: the fullest hot OSD over time for the four configurations, and the medians for all cases.

Fig. 1: fullest hot OSD over 72 h (critical case, 2%/day, seed 1).

!fig1_fullest_osd_timeline.png!

Fig. 2: medians over 10 seeds, blocked-write hours and hot-OSD backfillfull hours.

!fig2_complementarity.png!

Related: "ceph/ceph PR 70985":https://github.com/ceph/ceph/pull/70985 (mgr/balancer: balance when degraded if some PGs are backfill_toofull)

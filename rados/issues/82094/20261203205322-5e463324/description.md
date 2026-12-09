After a pool's PGs merge, the monitor can stop trimming osdmaps until the leader mon restarts.

@LastEpochClean::Lec::report@ truncates @epoch_by_pg@ to the pool's new pg_num, as #48212 added, but keeps the cached @floor@. The floor is recomputed only when the reporting PG's previous value equals it. If the PG that held the floor was merged away, no remaining PG ever matches it again, so the floor stays at that PG's last epoch. @get_lower_bound_by_pool@ keeps returning it and @osdmap_first_committed@ stops moving. The state lives only in the leader's memory, so restarting the leader mon clears it, and the next merge can stick it again. The code on main is the same.

Seen on Reef 18.2.8 after shrinking seven pools on one cluster:
* @osdmap_first_committed@ stayed at 4,119,868 for almost nine days while @last_committed@ passed 4,172,000, so the mons kept about 52,600 maps.
* The per-pool floors in @ceph report@ were exactly the shrunk pools, each below every current PG's last_epoch_clean. For one pool the floor was 4,119,986 while the lowest last_epoch_clean among its PGs was 4,134,041.
* No OSD was behind on @osd_epochs@ and no PGs were creating.
* A second cluster stuck the same way the morning a pool finished merging to 16 PGs.

The backlog also makes any stale client's catch-up much larger, see #43421.

The same truncation also leaves @next_missing@ past the end of @epoch_by_pg@. If the pool later splits again, the new PGs are treated as already reported, so the floor can be computed without them.

## Problem

The OSDMap grows with cluster size and placement state: OSD count, pools, and especially `pg_upmap`/`pg_upmap_items` entries. On large clusters (5000+ OSDs, tens of thousands of upmap entries — routine during balancer operation and upmap-based migrations), the encoded full map reaches multiple MB. Today, several components pay **O(full map size) synchronously on every epoch**, so total cost scales as *map size × epoch churn rate* — and churn is highest exactly when maps are largest (failure handling, backfill, upmap application/release, balancer activity):

1. **Mon leader, per proposal:** two `deepish_copy_from` of the full map, a full canonical encode + CRC in `encode_pending`, and the entire encoded full map embedded in the Paxos value — synchronously fsync'd at `begin`/`accept` on **every** monitor, on the dispatch thread, inside the `mon_lease`-derived election timeout window. Slow mon storage + fat map + fast churn is the classic recipe for lease timeouts and election storms.
2. **Mon store:** the full map is persisted per epoch in addition to the incremental, inflating RocksDB write amplification and store size during churn; pruning exists (osdmap manifest) but only retroactively.
3. **Every OSD, per epoch:** re-encodes the entire full map (needed only to verify `inc.full_crc`) and persists it alongside the incremental — cluster-wide aggregate write traffic of *N_osds × map size* per epoch.

None of this is architecturally necessary. Consensus only requires the delta to be durable; per-epoch full-map materialization is an implementation convention.

## Client-visible impact: epoch increments stall fast-pool IO

The per-epoch O(map) work is not just background overhead — it sits directly in the client IO path whenever the epoch advances.

When an OSD receives an op stamped with a map epoch newer than its own (the common case immediately after every epoch increment: clients and peer OSDs learn the new epoch first and stamp their messages with it), the op is parked in the PG slot until the OSD has ingested that epoch. Ingestion is the full synchronous chain in `handle_osd_map`: decode the incremental, copy the previous full map, apply, **re-encode the entire map and verify its CRC**, write both the incremental and the re-encoded full map into an ObjectStore transaction, wait for that transaction to commit, and only then publish the map and wake the parked ops. Every stage except the final wake scales with **full map size**, not with the size of the change.

On clusters with large OSDMaps we observe this routinely: a 4 KiB read or write against an all-NVMe metadata pool — a pool whose entire reason for existence is sub-millisecond latency — stalls for **hundreds of milliseconds, and multi-second in the worst cases** (map message batches of several epochs multiply the cost; ObjectStore commit latency under concurrent load adds to it). The op itself needs microseconds; it spends orders of magnitude longer waiting for an O(map) encode-and-persist ritual triggered by a map change that is typically **completely unrelated to the pool being accessed** — e.g. a backfill state transition or upmap adjustment in a cold EC data pool elsewhere in the cluster.

Because the OSDMap epoch is cluster-global, this couples the latency of the fastest pools to the churn of the slowest ones: any sustained source of epoch increments (balancer, backfill after a failure, upmap application/release during a migration — commonly ~1 epoch/s for hours) becomes a periodic cluster-wide latency spike train on every latency-sensitive pool, with spike amplitude proportional to map size. Operators see unexplained p99/p999 regressions on NVMe pools that correlate with osdmap epoch progression rather than with any load on those pools.

## Goal

Per-epoch synchronous work on every daemon (mon and OSD) bounded by **O(incremental size)**, with all O(map)-sized work amortized over a configurable interval, moved off critical paths, or eliminated. Concretely: mon proposal latency, Paxos value size, per-epoch mon store writes, per-epoch OSD map persistence, and the client-op stall on epoch increments must all become independent of `pg_upmap` count and map size. OSDMap size should cease to be a scaling bottleneck for large clusters.

## Non-goals / constraints

- No client-visible wire format changes: the canonical map encoding and the `inc.full_crc` end-to-end state-verification contract remain (kernel-client compatible). Detection *frequency* may become configurable; the check itself stays.
- Full-map materialization at daemon/client bootstrap remains O(map) — per-join data transfer, not per-epoch work.

## Staged plan

1. **OSD: periodic full-map checkpoints** *(first PR, ready)* — store the full map every Kth epoch instead of every epoch; rebuild intermediate epochs on demand from the nearest checkpoint plus incrementals; trim clamped to checkpoint boundaries; guarded by a new OSD superblock incompat feature with a backfill-and-clear path on disable; offline tools (`ceph-objectstore-tool`, `update-mon-db`) taught to rebuild. Per-epoch OSD map persistence drops from O(map) to O(inc) for N−1 of N epochs.
2. **Mon: amortized canonical CRC** — emit `inc.full_crc` every Kth epoch (`have_crc == false` is already a legal protocol state); the leader's full-map encode and the OSDs' verification re-encode become amortized O(map/K), composing with (1): verify exactly at checkpoint epochs. Trade: state-divergence detection lag of ≤K epochs for a defect class that is already rare.
3. **OSD: background checkpoint compaction** — decouple full-map checkpoint writes from the map-ingest transaction: ingest commits O(incremental) every epoch, bounding the client-op wake latency on epoch increments, while a background writer materializes full-map checkpoints. The gap since the last durable checkpoint is bounded by a hard max-pending limit with a forced synchronous checkpoint as backpressure; trim and rebuild already tolerate late checkpoints via store probing, so no additional persistent state is required.
4. **Mon: write-path snapshotting** — persist full maps every Kth epoch in the mon store, extending the existing osdmap-manifest reconstruct machinery (`get_full_from_pinned_map`) from historical epochs to recent ones; quorum-feature gated (store content is leader-driven via the shared transaction).
5. **Mon: slim the Paxos value** — stop embedding the full map in the consensus value; `begin`/`accept` fsync O(inc) on every monitor. Peons reconstruct and verify at checkpoint epochs. Quorum-feature gated.
6. **Research track: remove the remaining per-epoch O(map) CPU** — incremental canonical encoding (chunked encode cache + crc32c-combine) to restore per-epoch CRC verification at O(delta) with zero wire change; structurally-shared (persistent) in-memory OSDMap versioning to eliminate the per-epoch `deepish_copy_from` on both mon and OSD, making map application O(delta) end to end.

## Acceptance criteria

With 50k `pg_upmap` entries and sustained ~1 epoch/s churn:

- Mon `paxos.begin_latency`/`commit_latency` and Paxos value size independent of upmap count.
- Per-epoch per-OSD map write bytes O(incremental).
- Client IO latency spikes correlated with osdmap epoch increments on otherwise-idle latency-sensitive pools bounded by O(incremental) processing cost for non-checkpoint epochs; after stage 3, for all epochs. (Until stages 2/3 land, every Kth epoch still pays the full O(map) cost — the spike train thins by K×, the worst-case single spike remains.)
- No regression in map divergence detection outcomes (detection lag ≤K epochs).
- No client/kernel wire compatibility impact; each stage default-off and independently revertible.

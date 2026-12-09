<pre>
On a pool with allow_ec_optimizations and omap support, an acked omap update can be lost for good on
a primary-capable shard that is recovered while the PG is peered but not active.

EC omap updates are deferred: the update is carried in the PG log entry and applied to a shard's
ObjectStore only when the entry is rolled forward (PGBackend Trimmer::ec_omap()). PeeringState::activate()
rolls the log forward only when acting_set_writeable(), so in a PG that can only peer (fewer shards than
min_size, or a stretch PG that cannot go active) no shard applies its pending entries. Recovery still runs
in that state. Recovering a primary-capable shard reads the omap from a source shard's ObjectStore, which
does not have the pending update yet, so the recovered shard gets the omap as it was before the entry.

The recovered shard never applies the update afterwards. It was missing the object, and merging the
authoritative log set its can_rollback_to to the log head, so when the PG goes active the other shards
roll the entry forward and it does not. Reads served from that shard (usually the new primary) return the
old omap. EC deep scrub does not check omap (ECBackend::be_deep_scrub() sets omap_digest to -1, and the
shard-to-shard omap digest comparison is for replicated pools only), so nothing reports the divergence.

Seen twice in fault-injection testing of a two-zone EC 2+1 stretch pool on a development branch. Each
time an acked omap update was present on some primary-capable shards and missing from others, and a read
returned the old omap. In the case examined in detail, an omap_set_header + omap_set of 20 keys was
missing from the primary's shard, which had recovered its missing objects while the PG was
undersized+degraded+peered.

Reproducer: TestECOmapRecovery.SetKeysWhilePrimaryDownThenRecoverWhilePeered in
unittest_ecfailover_with_peering (linked PR):
1. Write an object with omap keys a..e.
2. With the primary's OSD down, set keys x, y and remove a, b in one op.
3. Raise min_size to k+m, mark one more OSD down and bring the primary back: the PG can only peer and the
   primary is missing the object.
4. Recover the primary's shard, restore min_size, and write twice so the entry rolls forward everywhere.
Expected: every primary-capable shard has c, d, e, x, y. On main (b8d62f134cb) the primary's shard has
a, b, c, d, e in all 8 optimized EC configs with m >= 2 (the k=2 m=1 configs are skipped: they cannot
recover with a second shard down). The same sequence with the recovery done while the PG is active passes.
</pre>

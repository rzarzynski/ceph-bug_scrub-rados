<pre>
On a pool with allow_ec_optimizations and omap support, deep scrub never checks omap.
ECBackend::be_deep_scrub() hashes only the shard's data and sets omap_digest to -1 for every object,
and the scrub backend compares omap digests only for replicated pools. An object whose omap differs
between primary-capable shards is reported clean, so nothing reports the divergence and repair does
not fix it.

This hides omap divergence such as https://tracker.ceph.com/issues/81630: there a deep scrub of the
affected PG reported "deep-scrub ok" while the primary's shard was missing an omap header and 20 keys
that the other primary-capable shards had.

Reproducer: TestECOmapRecovery.DeepScrubDetectsOmapDivergence in unittest_ecfailover_with_peering
(linked PR). It writes omap keys, lets later writes roll them forward on every primary-capable shard,
removes one key from one non-primary shard's ObjectStore and deep scrubs the object through the scrub
backend. On main (b8d62f134cb) the scrub reports no inconsistency in all 10 optimized EC configs.
</pre>

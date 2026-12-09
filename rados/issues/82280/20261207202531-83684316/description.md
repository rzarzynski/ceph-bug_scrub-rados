h3. Summary

When the upmap balancer has to move a significant number of PG shards into a CRUSH bucket, the shards it moves land at position 0 of the PG (the primary, shard 0 for EC pools) far more often than at any other position. PG counts end up perfectly balanced, but the OSDs in that bucket end up with several times the average number of primaries, so they take several times the average client read load.

h3. Observed in production

Reef 18.2.7, 1,600 NVMe OSDs, EC 6+2 pool with 16,384 PGs, failure domain rack (80 racks x 2 hosts), identical CRUSH weights, balancer in upmap mode, no primary affinity or pg_upmap_primary set.

* PG counts are balanced: ~84 shards per OSD.
* Primaries in the EC pool are not: mean 10 per OSD, but ~50 per OSD on the two hosts of one rack, and 22-25 on the next five hosts.
* 94% of the primaries on those two hosts (953 of 1,019) were placed there by pg_upmap_items, against 28% across the pool.
* One of these two hosts was added to the cluster after the others.
* Host read load follows primary count, and the two hosts hit osd_client_message_cap first during read bursts (see #62512).

h3. Cause

Two places in the upmap code always scan PG positions from 0 upwards and keep the first candidate:

# @CrushWrapper::_choose_type_stack()@, in the loop after "check if any buckets have overfull leaves but no underfull candidates": when an intermediate bucket (e.g. a rack) has overfull leaves but no underfull candidates, the first alternative bucket that has underfull OSDs is handed to the lowest position whose leaves are overfull. That is usually position 0.
# @OSDMap::find_best_remap()@ keeps the position whose original OSD has the largest deviation, using a strict @>@. Deviations are integer PG counts minus a common target, so ties are frequent, and a tie always goes to the lowest position.

Neither function looks at primaries. The effect is a systematic bias in which shard the balancer moves. It stays mild in normal operation but becomes extreme when the balancer, rather than CRUSH, has to fill a bucket from other buckets. One way to get there is a rack whose bucket weight is lower than the sum of its OSD weights: @calc_pg_upmaps()@ targets leaf weights (@_get_take_weight_osd_map()@), while CRUSH follows bucket weights.

The code is unchanged in Reef, Squid, Tentacle and main.

h3. Reproduction

Offline with osdmaptool 19.2.3 (function bodies identical to Reef):
* 40 racks x 2 hosts x 4 OSDs.
* A pool of size 8 with "chooseleaf indep 0 type rack" (EC 6+2 stand-in).
* rack00 starts with one host. The second host is added later, with rack00 at a bucket weight of 2 instead of 8.

After @osdmaptool --upmap --upmap-deviation 1 --upmap-active@:

|_. |_. stock |_. patched |
| primaries per OSD in rack00 (pool mean 8.0) | 23-36 | 3-14 |
| share of rack00 primaries placed by upmap | 94% | 76-82% |
| shards moved between racks that land at position 0 | 39-42% | 12-15% |
| shards moved within a rack that land at position 0 | 20% | 14% |
| PGs per OSD after balancing | 63 everywhere | 63 everywhere |

An unbiased distribution would put 12.5% of moves at each position.

The new unit test @OSDMapTest.calc_pg_upmaps_no_primary_bias@ (20 racks x 2 hosts x 4 OSDs, size-8 EC pool, rack-0 at 1/4 of its weight):
* Without the fix: 34.6% of remapped shards at position 0, and 19.4 primaries per OSD in rack-0 against a mean of 6.4.
* With the fix: 13.8% at position 0, and 7.5 primaries per OSD in rack-0.

h3. Proposed fix

Seed both scans with @pg.ps()@: start at position @seed % size@ instead of 0 and wrap around. The balancer still does not consider primaries, but moved shards are spread evenly over positions, so the primary distribution keeps following CRUSH. In the tests above it makes the same number of changes and reaches the same PG distribution.

Existing pg_upmap_items are not touched. Only new balancer moves are affected, so an upgrade causes no data movement, and existing skews are not corrected by themselves.

Workaround: primary affinity on the affected OSDs.

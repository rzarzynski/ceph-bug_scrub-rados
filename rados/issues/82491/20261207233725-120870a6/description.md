h3. Problem

@CrushWrapper::get_rule_weight_osd_map()@ (@src/crush/CrushWrapper.cc:2556-2589@) does not match the placement logic of @crush_do_rule()@ (@src/crush/mapper.c@) for multi-take CRUSH rules:

1. *Asymmetric root weights across @take@ steps (e.g. hybrid SSD+HDD rules):*
   Commit @3bd34683e797@ (#56650 / https://github.com/ceph/ceph/pull/47189) moved @sum@ and @m@ outside the step loop so all @CRUSH_RULE_TAKE@ steps accumulate raw subtree weights into a single @sum@ before calling @_normalize_weight_map(sum, m, pmap)@, without inspecting @CHOOSE*@ or @EMIT@ steps.
   This only works when all @take@ roots have equal total weight and emit equal replica counts (symmetric stretch clusters). When @take@ roots have different total weights (e.g. a hybrid rule taking 1 replica from @default~ssd@ and 1 from @default~hdd@), merging their raw weights makes each tier's share proportional to its bucket weight rather than the number of replicas emitted by each @take@ scope.
   (Meanwhile, on Squid where https://github.com/ceph/ceph/pull/47189 was not backported, each @take@ normalizes to 1.0 independently so a 2-take weight map sums to 2.0, cutting @MAX AVAIL@ in half for @1 + 1@ rules.)

2. *@arg1 <= 0@ (@firstn 0@, @firstn -1@) and @EMIT@ truncation require pool @size@ (#19818, #38624):*
   In @crush_do_rule()@, @arg1 <= 0@ resolves to @numrep += result_max@ (@src/crush/mapper.c:942@), and @CRUSH_RULE_EMIT@ clamps emitted items to @result_max - result_len@ (@src/crush/mapper.c:1017@). Without knowing pool @size@, rules using @firstn -1@ or @firstn 0@, or rules whose @choose@ steps exceed @size@ (such as the @"choose 2 + choose 2 but pool size may only be 3"@ case noted in the comment at @src/crush/CrushWrapper.cc:2571-2572@), cannot be weighted correctly.

3. *@take osd.N@ (@n >= 0@) overwrites @sum = 1.0@:*
   At @src/crush/CrushWrapper.cc:2578-2580@, a @CRUSH_RULE_TAKE@ targeting a specific OSD (@n >= 0@) assigns @sum = 1.0@ instead of normalizing per @take@, overwriting any @sum@ accumulated from previous @take@ steps.

h3. Empirical comparison against @crush_do_rule()@

We hit this on a Squid cluster with @size = 2@ pools using this rule (@take default~ssd; chooseleaf firstn 1 type host; emit; take default~hdd; chooseleaf firstn 1 type host; emit@): the hybrid pool reports the exact same @MAX AVAIL@ as an SSD-only @size = 2@ pool on the same cluster, although it writes only one replica per object to SSD, i.e. half of the expected value. Applying @main@'s merged-sum normalization to the same OSD stats would instead move the bottleneck to the heavier HDD tier.

Comparing @crush_do_rule()@ actual placement (400k samples, SSD:HDD subtree weight ratio 1:3) against @main@ and the @size@-aware fix across 7 rule shapes:

| Case (Rule / Pool size) | Real (@crush_do_rule@) | @main@ | @size@-aware fix |
| A. @ssd firstn 1 + hdd firstn 1@ (size 2) | 0.500 : 0.500 | 0.250 : 0.750 (wrong) | 0.500 : 0.500 |
| B. @ssd firstn 1 + hdd firstn -1@ (size 3) | 0.333 : 0.667 | 0.250 : 0.750 (wrong) | 0.333 : 0.667 |
| C. @ssd firstn 1 + hdd firstn 2@ (size 3) | 0.333 : 0.667 | 0.250 : 0.750 (wrong) | 0.333 : 0.667 |
| D. @ssd firstn 2 + hdd firstn 2@ (size 3) | 0.667 : 0.333 | 0.250 : 0.750 (wrong) | 0.667 : 0.333 |
| E. @ssd firstn 0 + hdd firstn 0@ (size 2) | 1.000 : 0.000 | 0.250 : 0.750 (wrong) | 1.000 : 0.000 |
| F. @take hdd firstn 1; take osd.0@ (size 2) | 0.500 : 0.500 | broken (@sum=1.0@) | 0.500 : 0.500 |
| G. Symmetric @dc1 2 + dc2 2@ (size 4, #56650) | 0.500 : 0.500 | 0.500 : 0.500 | 0.500 : 0.500 |

*(Note: Case A demonstrates the asymmetric @take@ weight mismatch on @main@ even when replica counts are explicit and independent of pool @size@; Cases B, D, and E additionally require pool @size@).*

h3. Proposed fix

See https://github.com/ceph/ceph/pull/73342:

* Add a @size@-aware overload @CrushWrapper::get_rule_weight_osd_map(unsigned ruleno, int size, map<int,float> *pmap) const@ that normalizes each @TAKE@ scope against its own subtree weight sum, weighted by the number of items it emits after resolving @arg1 <= 0@ against @size@ and clamping at @EMIT@.
* In @PGMap::get_rules_avail()@, pass the pool @size@ when all pools using a rule share a single @size@, and fall back to the @size@-independent overload if pools with different @size@ values share the same rule (keeping @PGMapDigest@ at @v = 5@ unless maintainers prefer bumping to @v = 6@ to key by @(ruleno, size)@ or @pool_id@).
* Leave @OSDMap@ callers (@check_pg_upmaps()@, @get_osds_weight()@, @calc_rbs_fair()@) on the existing 2-argument overload in this PR so upmap cancellation and balancer targets do not change on upgrade; balancer callers can be switched in a follow-up once #79493 / https://github.com/ceph/ceph/pull/71053 lands.

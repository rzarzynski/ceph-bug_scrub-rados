<pre>
A replicated or erasure coded pool can be stretched over num_zones zones (CRUSH buckets, datacenter by default).
Each zone holds a full copy of the data, replica copies of a replicated pool or a whole set of k+m shards of an
erasure coded pool, and min_size applies to each zone. In this release a pool has one or two zones, and an erasure
coded pool over two zones must be FastEC. Global stretch mode (ceph mon enable_stretch_mode) now works through such
pools.

Code: https://github.com/ceph/ceph/pull/72643
Tests: https://github.com/ceph/ceph/pull/72644
Fix pack: https://github.com/ceph/ceph/pull/73724
Design: doc/dev/osd_internals/erasure_coding/ec_stretch_cluster.rst; user documentation in doc/rados.

The attached pools-over-zones-tests.md summarises the testing: one-off manual tests, the teuthology tests added
(what has run and what has not) and the unit tests added. The attached pools-over-zones-test-results.md lists every
test run for these PRs, with its status and evidence, and the tests still to run. Both are updated as tests complete.

Follow-ups:
- https://tracker.ceph.com/issues/82959 Umbrella compatibility: require one client feature, pool migration and
  incompatible clients, the upgrade commit after a backport, and Umbrella clients' split reads.
- https://tracker.ceph.com/issues/82960 show an erasure coded pool's settings in "ceph osd pool ls detail".
- https://tracker.ceph.com/issues/82973 cancel an upmap that crowds a replicated PG over zones into one zone.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

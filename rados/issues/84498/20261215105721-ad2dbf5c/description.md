Running 'ceph osd require-osd-release vampire' on a tentacle cluster raises the release past umbrella and to NUM_ZONES_RELEASE in one OSDMap update. In that update, copy_default_profile_to_pools() moves every erasure coded pool on profile 'default' to a copy of it, <pool>-k<k>-m<m>, which is only pending in pending_inc. The same update is the first umbrella+ epoch. Its block in OSDMonitor::encode_pending() looks up each pool's profile with get_erasure_code(), which returns -EAGAIN for the pending copy. So for those pools:
- no EC shard counts are stored, and the mon logs "encode_pending Warning: could not parse erasure code profile for pool N";
- maybe_enable_pool_split_ops() returns early, so a FastEC pool never gets split_reads (no EC direct reads).

Nothing sets either later. Pools on named profiles are not affected. This is the case left open by https://github.com/ceph/ceph/pull/73541 (#82537).

Reproducer, on one mon at tentacle:
ceph osd pool create ecdefault 8 8 erasure
ceph osd pool set ecdefault allow_ec_optimizations true
ceph osd require-osd-release vampire --yes-i-really-mean-it
ceph osd pool ls detail shows ecdefault on profile ecdefault-k2-m2, without split_reads, and the mon log has the warning above.

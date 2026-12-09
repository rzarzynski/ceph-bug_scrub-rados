The only case that osd_find_best_info_ignore_history_les would work for erasure coded pools is if an interval didn't have changes anyway.  If a shard is allowed to peer for an erasure coded pool it can only cause incorrectly decoded objects if needing to recover/backfill.  I believe this is what caused a crash:

/builddir/build/BUILD/ceph-12.2.5/src/osd/ECUtil.cc: 59: FAILED assert(i->second.length() == total_data_size)

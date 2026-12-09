The OSD methods to map a PG return primary as an int, not pg_shard_t (osd + shard).

Objecter compensates for this with
<pre>
    if (pi->is_erasure()) {
      for (uint8_t i = 0; i < acting.size(); ++i) {
        if (acting[i] == acting_primary) {
          spgid.reset_shard(shard_id_t(i));
          break;
        }
      }
    }
</pre>
which may be wrong if there are multiple shards on the same OSD and the primary isn't the first one.

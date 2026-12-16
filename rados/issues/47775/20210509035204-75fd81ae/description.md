We have an S3 cluster with OSDs running out of memory due to the large amount of ram needed to hold 3000 pglog entries.

osd_max_pg_log_entries = 3000
osd_min_pg_log_entries = 3000

dump_mempools:

            "osd_pglog": {
                "items": 445728,
                "bytes": 1299377741
            },

(This is on an osd with osd_memory_target = 2GB, and the osd has 112 PGs).

So we would like to be able to set something like osd_pg_log_memory_limit which would automatically decrease osd_max_pg_log_entries when the osd_pglog mempool is oversized.

Thanks!

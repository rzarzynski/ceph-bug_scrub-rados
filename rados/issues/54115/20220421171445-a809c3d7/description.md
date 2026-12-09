Even after all PGs are active+clean, we see some OSDs consuming high amount memory. From dump_mempools, osd_pglog consuming most of the memory. With default value of osd_min_pg_log_entries=3000 and osd_max_pg_log_entries=3000, we see OSDs consuming more than osd_memory_target=8GB (RSS size was more than 12GB).

After changing the osd_min_pg_log_entries and osd_max_pg_log_entries to 500, osd_pglog usage reduced from 11GB to 800MB.
<pre>
$ cat ../mempools_before/osd.123.dump_mempools.before
{
    "mempool": {
        "by_pool": {
            "osd_pglog": {

                "items": 692435,
                "bytes": 11393916042
            },
            "osdmap": {
                "items": 252349,
                "bytes": 6828016

        "total": {
            "items": 40362928,
            "bytes": 12948787040
        }
    }
}
---
$ cat osd.123.dump_mempools.after 
{
    "mempool": {
        "by_pool": {
            "osd_pglog": {
                "items": 450645,
                "bytes": 824858061
            },
            "osdmap": {
                "items": 252349,
                "bytes": 6828016
            },

        },
        "total": {
            "items": 40837967,
            "bytes": 2455247161
        }
    }
}
---
</pre>

We could not ascertain a way from the osd debug logs to know whether specific pg_log entry/entries is/were big in size and occupying most of the memory area.

The improvement is needed to log pglog size in osd log (for debug_osd=20) if it's exceeding defined new config variable osd_warn_on_max_pglog_size (default to 128 MB ?).

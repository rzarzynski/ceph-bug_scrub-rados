OpTracker::dump_ops_in_flight() samples "now" once and then walks the
in-flight shards, taking each shard lock in turn. Ops registered by other
threads while it walks have an initiated_at later than that "now".
TrackedOp::dump() prints "age" as now - initiated_at, and since the
utime_t subtraction is unsigned, the result wraps around to about
2^32 seconds:

<pre>
"description": "client_request(client.4554:1823551 create ... #0x10000224083/file.mdtest.11.71257 ...)",
"age": 4294967296.0,
</pre>

The same subtraction is used in two more places:

* dump_blocked_ops (print_only_blocked): an op that has just been
  registered compares as older than the complaint time and can be listed
  as blocked.
* OpTracker::get_age_ms_histogram(): such an op is counted in the
  largest bin.

The slow request warnings (check_ops_in_flight) compare initiated_at with
now - complaint_time and are not affected.

h3. How to reproduce

Put an MDS or OSD under load and poll
@ceph daemon <name> dump_ops_in_flight@. On a vstart cluster (1 MON,
3 OSD, 1 MDS) running rados bench (64 threads, 4 KiB writes) and 8
ceph-fuse writers creating empty files, 60 s of polling gave:

<pre>
osd.0: 229 of 4431 dumped ops with age > 1e6 s (in 16 of 38 dumps)
mds.a: 199 of 19547 dumped ops with age > 1e6 s (in 29 of 38 dumps)
</pre>

Tools that filter ops by "age", such as monitoring or scripts looking for
stuck requests, are misled by these entries.

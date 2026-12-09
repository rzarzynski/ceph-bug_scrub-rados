* With `debug_osd` 15 or higher, a log line called `log_op_stats` is output, which ends with a reported latency value `lat`.
* This line can be output several 10's of milliseconds after the op actually completes.
* However, the `PrimaryLogPG::log_op_stats` uses `ceph_clock_now` as the time for calculating the op duration (lat) instead of the time when the op completed.
* This can result in an arbitrarily higher latency value being reported.

https://github.com/ceph/ceph/blob/main/src/osd/PrimaryLogPG.cc#L4384-L4387

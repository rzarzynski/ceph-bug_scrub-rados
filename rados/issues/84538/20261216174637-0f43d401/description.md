<pre>
Since https://github.com/ceph/ceph/pull/72713 (https://tracker.ceph.com/issues/79814), Elector::dead_ping() sends a new MMonPing to a dead peer every mon_elector_ping_timeout (2 s by default). Mon-to-mon connections are lossless, so while the peer is down none of these probes is delivered or dropped: each one stays queued on the connection, holding its own encoded copy of the ConnectionTracker (about 4 KB).

Measured on a 3-mon vstart cluster with the umbrella backport (https://github.com/ceph/ceph/pull/73167), with mon.c killed: buffer_anon on each surviving mon grows linearly by about 150 items and 600 KB every 5 minutes (about 160 MiB a day), one buffer per probe. Without the change it stays flat.

Everything is freed within a minute of mon.c coming back, so it is not a leak. But it grows for as long as the peer stays down:
- a stretch cluster that loses a data site (two mons) for a week holds about 2 GB extra on each surviving mon;
- a dead mon that is never removed from the monmap keeps it growing.

Expected: at most one probe per dead peer waiting in the messenger. dead_ping() should send a new probe only once the messenger has let go of the previous one, either delivered or discarded by a session reset (the 79814 case), so that the 79814 fix keeps working.

main has this since dcfa98c069 (v21.3.0-5039). The backports of 79814 (82187, 82188, 82189; umbrella PR https://github.com/ceph/ceph/pull/73167 is still open) would carry it.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

h2. Current state

A cephx service ticket carries the time it was created and the time it expires. "cephx_verify_authorizer":https://github.com/ceph/ceph/blob/abacc73c177d5b10450bb913cd29a695a830b33b/src/auth/cephx/CephxProtocol.cc#L536-L552 checks that the timestamps agree with each other, but not against a clock. This was a deliberate choice in "the review":https://github.com/ceph/ceph/pull/71231#discussion_r3836213972 of "PR 71231":https://github.com/ceph/ceph/pull/71231, which added that check, because a daemon should not rely on its own clock or on a TTL setting that may only be configured on the monitor.

A ticket therefore stays usable after it expires, as long as the daemon still holds the rotating service key that sealed it. The caps in a ticket are fixed when it is issued, so a client that keeps presenting an old ticket keeps the caps it had at that time, also after they were reduced.

This is long-standing behavior (v18.2.0 has no expiry check either). The "architecture docs":https://github.com/ceph/ceph/blob/abacc73c177d5b10450bb913cd29a695a830b33b/doc/architecture/scalability-high-availability.rst#L170-L171 say the opposite, that an expired ticket cannot be used.

h2. Goal

We decide what the expected behavior is.

Either we correct the docs or we let daemons reject a ticket once it has expired in some manner (or something in between). 

h2. Options (non-exhaustive)

* *Docs only.* Daemons keep accepting a ticket until its rotating key is retired. The docs say so, describe how long an expired ticket stays usable, and tell operators how to revoke a client's access at once.
* *Enforce expiry.* A daemon takes the creation time of the newest rotating service key it holds as its notion of "now", and rejects tickets that expired before it. The keys already carry the time the monitor created them. With the default @auth_service_ticket_ttl@ of one hour and three rotating keys, this would bound how long an expired ticket stays usable.


Which option do we want? What other options do you see?

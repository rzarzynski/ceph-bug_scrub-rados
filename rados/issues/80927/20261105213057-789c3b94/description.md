@PeeringState::GetInfo::react(MNotifyRec)@ erases the sender from @peer_info_requested@ before @proc_replica_notify()@ looks at the notify. @proc_replica_notify()@ discards a notify the peer sent before its current up_from (the @has_been_up_since()@ check from #12990). Such a notify therefore ends GetInfo's wait for the peer's reply without providing its info, and GetInfo can finish once the other peers reply.

When that peer is the only surviving OSD of an interval that went read-write, the primary goes on without its info. It chooses the authoritative log without that interval, and activates without the writes acknowledged in it.

h3. Sequence (replicated pool, size 2, min_size 1; OSDs 0, 1, 2)

# The PG is active+clean on [0,1]. osd.0 is marked down; osd.1 goes active alone and acknowledges a write.
# osd.1 fails and is marked down and out. osd.0 returns as primary of [0,2] and waits in Down for osd.1, the only OSD of the interval that took the write.
# osd.0 falls behind on maps. osd.1 comes up (out, a stray), processes its map, and sends osd.0 a notify. osd.1 is then marked down and comes up again, so its up_from is now after that notify's epoch.
# osd.0 processes the maps in one batch: the prior set no longer blocks on osd.1, so GetInfo queries osd.1 and osd.2.
# osd.1's older notify arrives first. It is newer than osd.0's last peering reset, so @old_peering_msg()@ lets it through, but @proc_replica_notify()@ discards it. GetInfo has already erased osd.1 from @peer_info_requested@.
# osd.2's reply completes GetInfo. osd.0 goes active on [0,2] at the log it had before the write: the write osd.1 acknowledged is lost.

h3. Reproducer

@unittest_peeringstate@, @StaleNotifyCompletesGetInfo@ (in the PR) drives these steps through the real PeeringState. On main, GetInfo is already in WaitUpThru when it should still be waiting for osd.1, and the primary activates at 0'0 instead of the write's 6'1. With the fix it waits, takes osd.1's info, and activates at 6'1.

h3. How it was found

With a P model of PG peering: https://github.com/mmgaggle/ceph/tree/wip-formal-p-pg-models (src/test/formal/p/pg_peering: tcScriptStaleNotify, tcScriptMin2StaleNotify). The model's property, that a write acked by an interval's primary is in the log of every primary that activates later, fails on this sequence. It holds with the fix (tcFixScriptStaleNotify, tcFixFlap).

h3. Fix

Erase the peer from @peer_info_requested@ only once @proc_replica_notify()@ has accepted its notify: https://github.com/ceph/ceph/pull/72113

Affected: every release since the filter was added in 2015, including the 0.80.11 and 0.94.x backports, through main.

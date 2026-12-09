After a whole-cluster restart of an optimized EC pool, replicas abort on the first write of the new interval at
<pre>PGLog.h:673 ceph_assert(head.version == 0 || e.version.version > head.version)</pre>
through @PGLog::IndexedLog::add <- PeeringState::add_log_entry <- PeeringState::append_log <- ECBackend::handle_sub_write@. The entry carries the new epoch and a counter the replica's head already has (@40455'25505236@ against a head of @40412'25505236@).

Traced with debug_osd 10 on the primary (v20.2.4 + the EC peering fixes of PR #72228, 55 OSDs, 8+3, all 55 OSDs SIGKILLed under load and restarted staggered):

# Interval A (below min_size, peered): the primary's own log is authoritative, @apply_pwlc@ rolls the data shards forward to the head and @activate()@ distributes the pwlc map (epoch A).
# Interval B: a returning shard has the oldest last_update and is the authoritative log; @proc_master_log@ finds the last write divergent, rolls the head back by one and rolls pwlc back (@consider_adjusting_pwlc@ "rolled backward"); the pwlc epoch stays A.
# GetMissing: the logs of the shards that are ahead are rewound by @proc_replica_log@, which also rolls back the copies of pwlc in the primary's view (PR #71579).
# WaitUpThru: a new osdmap epoch arrives; a parity shard that logged the rolled-back write re-notifies with its own info, whose pwlc copy still has epoch A and toversions one past the new head. @proc_replica_notify@ takes it (its last_update differs from the primary's rewound view), @update_peer_info@ prefers the higher toversion within one epoch, the primary's map is past its head again and @apply_pwlc@ re-advances the data shards in the primary's view.
# @activate()@ stamps the map with the activation epoch and sends it as definitive with empty catch-up logs; the data shards rewind on merge_log and are advanced past the primary's head again by @apply_pwlc@.
# The first write of the interval reuses the rolled-back counter: assert on every shard that applied the range.

Invariant violated: at activation no pwlc toversion may exceed the primary's log head.

Fix (PR #73412, https://github.com/ceph/ceph/pull/73412): a rollback of pwlc on the primary during peering gives the map the current osdmap epoch so stale copies lose the merge; @activate()@ trims the map to the log head before stamping it. Unit test @PeeringStateTest.PwlcStaleCopyAfterRollback@ reproduces the merge through the notify path and fails on main.

Same symptom as #80360 (fixed in @PGLog::proc_replica_log@ by PR #71579); this is the merge in @PeeringState::update_peer_info@, reachable by any other arrival of the peer's info.

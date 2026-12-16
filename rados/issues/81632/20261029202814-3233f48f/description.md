<pre>
A PG whose merge is pending is peered but not active until it is clean and has merged, so every client
op on it is backed off. If it needs backfill first, three problems in the backfill reservation code can
keep it waiting behind another PG's backfill indefinitely:

1. No priority boost. PeeringState::get_backfill_priority() gives a merge-pending PG the normal backfill
   priority, although it blocks I/O like a PG below min_size, which gets
   OSD_BACKFILL_INACTIVE_PRIORITY_BASE. Its local and remote requests cannot preempt the backfill of a PG
   that is only degraded.

2. A local preempt is lost while waiting for a remote reservation. If the primary's local reservation is
   preempted in WaitRemoteBackfillReserved, the preempt event (DeferBackfill) has no reaction in that
   state and Active discards it. The PG goes on waiting for the remote reservation without holding a
   local one, and never requests a local one again.

3. ceph pg force-backfill does not raise a request that is already queued remotely. SetForceBackfill
   raises the priority of the primary's local reservation, but the request queued on the backfill target
   keeps its old priority, so forcing backfill does not help a PG queued behind another PG's remote
   reservation.

Seen in fault-injection testing of a two-zone EC 2+1 pool on a development branch (these code paths are
the same on main). pg_num was reduced from 16 to 8; while PGs 2.0 and 2.8 were waiting to merge, an OSD
returned and they became remapped+premerge+backfill_wait+peered. PG 2.1's backfill held that OSD's only
remote backfill slot (priority 153) and was blocked on an object locked by a copy-from whose source object
was in 2.0; the copy-get to 2.0 was backed off because 2.0 was not active. The requests of 2.0 and 2.8
were queued behind it at priority 110, and the primary of 2.0 had lost its local reservation to a
preempt as in (2). force-backfill did not change the queued requests (3). Nothing timed out and client
ops on 2.0 and 2.8 hung until the PGs were re-peered with force-backfill set: the new requests at
priority 254 preempted 2.1, the backfill finished within a second, the merge completed and the copy-from
finished.

Reproducers: three tests in unittest_peeringstate (linked PR). On main (b8d62f134cb) all three fail:
- MergePendingBackfillPriority: pg_num_pending drops from 2 to 1 and an OSD is swapped, so the merge
  target needs backfill. The PG is premerge, peered and not active; its local and remote reservations are
  requested at 110 (expected at least OSD_BACKFILL_INACTIVE_PRIORITY_BASE, 220).
- LocalBackfillPreemptedWhileWaitingForRemote: the backfill target's grant is held and the primary's
  local reservation is preempted; the PG stays in WaitRemoteBackfillReserved.
- ForceBackfillWhileWaitingForRemote: the backfill target's grant is held and backfill is forced; the
  local reservation is raised to 254 but the request on the target stays at 110.
</pre>

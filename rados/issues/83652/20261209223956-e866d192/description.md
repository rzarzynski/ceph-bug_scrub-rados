<pre>
Under OSD thrashing, a migration copied 7 of 334 objects in 4 hours:
https://pulpito.ceph.com/jamiepryde-2026-11-26_23:00:57-rados-wip-jamiepryde-pool-migration-fix-pack-1-261126-distro-default-trial/798898/
rados/thrash, replicated 2/2, thrashers/pggrow, workloads/dedup-io-snaps, with pool migration
enabled. The same job without migration passed in 7.5 minutes:
https://pulpito.ceph.com/jamiepryde-2026-11-26_22:40:44-rados-wip-jamiepryde-pool-migration-fix-pack-1-261126-distro-default-trial/798796/

Build 1cd35513b0a = main 40e758bb5bf + pool migration fix pack 1.

Source PG 4.16 (8 objects) migrates to target PG 5.16. Its primary, osd.10, logged 40 copy
failures with -EBUSY and 306 copies drained with -EIO as a result. Two things feed this.

1. Stale copy-from ops count as failures of the current attempt.
When the target PG changes interval it cancels its copies and requeues the source's copy-from
ops instead of dropping them (osd.4, 5.16 primary, e125):
    cancel_copy 5:697adba2:::trial17629886-41:head from 4:697adba2:::trial17629886-41:head @4 v6
    requeue_op osd_op(osd.10.21:15 5.16 5:697adba2:::trial17629886-41:head [copy-from ver 6 in=54b] ... e45)
At e126 they run before any new reservation exists:
    copy_from with pool migration flag but target is not in migrating state
    do_osd_ops error: (16) Device or resource busy
The source counts each of these as a failure of its current migration: it quiesces, drains
every copy in flight, and asks for a new reservation:
    handle_pool_migration_copy_failure 4:6ae1a57d:::trial17629886-4:head failed with -16
    handle_pool_migration_copy_failure entering quiesce mode for retry (error (16) Device or resource busy), draining 4 in-flight migrations and 0 pending deletes

2. Recovery preempts the migration reservation as soon as it is granted.
Migration reserves remote recovery slots at priority 70, so recovery at priority 190 preempts
it. At 03:57:07 replica osd.13 granted the target's reservation for 5.16 and revoked it in the
same millisecond, after osd.15 asked it for recovery reservations for 4.f and 4.17:
    03:57:07.186 <== osd.15 MRecoveryReserve(4.f REQUEST prio: 190 e126/126)
    03:57:07.186 <== osd.15 MRecoveryReserve(4.17 REQUEST prio: 190 e126/126)
    03:57:07.193 --> osd.4 MPoolMigrationReserve(5.16 GRANT e126/126)
    03:57:07.193 --> osd.4 MPoolMigrationReserve(5.16 REVOKE e126/126)
The revoke is the preempt callback that RepNotRecovering::react(RemotePoolMigrationRequest)
passes to request_remote_recovery_reservation(). The target left MigratingTarget 0.1 ms after
entering it, and the source's next copy-from (osd.10.21:25, e126) got EBUSY again. The source
re-requests the reservation straight away, with no backoff.

With the thrasher running, a recovery request is nearly always pending on one of the target's
OSDs, so the cycle (grant, preempt, EBUSY, quiesce, re-request) repeats for hours. In the
longer windows a copy can also stall: osd.4 held copy-from osd.10.21:78
(trial17629886-41:2, sent at e644) until it dropped it at e747 (04:13:25), about 15 minutes
later. That part is not root-caused yet.

To decide:
* Stale requeued copy-from ops should not fail the current attempt. Either the target drops
  them on an interval change (as it already does for ops from before an interval change:
  "changed after 644, dropping"), or the source ignores EBUSY replies to ops sent before its
  latest reservation request.
* Whether migration should be preemptible by recovery at all. If it is, a preempted migration
  should back off before re-requesting, and not drain and restart all its in-flight copies.

Related: in the same job the migration started 2 s after the thrasher raised pg_num from 24
to 26, so the source's pgp_num stayed at 24 (#83644). 5.16 and 4.16 are below pgp_num, so
that is not what stalled this PG.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

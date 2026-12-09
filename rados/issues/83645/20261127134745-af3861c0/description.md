<pre>
A backfill target applied osd_repops for an object before an earlier MOSDPGBackfillRemove of the
same object. The remove then deleted the object the repops had just written, and the next repop
(truncate + setattrs) aborted the OSD:

  bluestore(...) _txc_add_transaction error (2) No such file or directory not handled on
  operation 15 (op 1, counting from 0)
  src/os/bluestore/BlueStore.cc: 12979: ceph_abort_msg("unexpected error")
   2: BlueStore::_txc_add_transaction()
   5: ReplicatedBackend::do_repop()

Since 69a17bdb0f0 (osd/: add MSG_OSD_PG_(BACKFILL|BACKFILL_REMOVE|SCAN) as recovery messages),
MOSDPGBackfillRemove is queued on the replica as a PGRecoveryMsg, and under mclock the primary
gives it the recovery op priority, so it goes to the background_recovery class. osd_repop is a
PGOpItem in the immediate class, so the scheduler can dequeue a later repop of the same PG first.
A remove has no reply, and once the primary has sent it, last_backfill_started covers the
object, so the next client write to the object goes to the backfill target as a full
transaction without waiting for the remove to complete.

Seen in fault-injection testing of a vstart cluster (replicated size 3, 8 OSDs, mclock), on
https://github.com/ceph/ceph/pull/72783. That PR does not change this code, so the same
sequence can happen on main. PG 18.19, primary osd.4, backfill target osd.7. The object test1
was being removed and recreated by ceph_test_rados_io_sequence. Message order on the wire to
osd.7, and the order osd.7 applied them:

  msg 511  backfill_remove(18.19 e7116 18:9d0fdbbd:::test1:head,7094'9978)   received 04:05:20.953
  msg 513  pg_backfill(progress 18.19 lb 18:9d0fdbbd:::test1:head)
  msg 514  osd_repop test1 v7116'15789  applied .954 (_touch, write)
  msg 515  osd_repop test1 v7116'15790  applied .956 (_truncate)
  msg 516  osd_repop test1 v7116'15791  applied .958 (_remove)
  msg 517  osd_repop test1 v7116'15792  applied .960 (_touch, write)
  msg 511  backfill_remove dequeued at .961 (prio 5, latency 7.7 ms): removes test1
  msg 518  osd_repop test1 (truncate 360448 + setattrs _ and snapset) -> ENOENT -> abort

If the next repop had been a full overwrite instead, the replica would have dropped the object
silently and only a scrub would find it.

With wpq the remove keeps the message's default priority, so it is ordered with the repops and
this cannot happen.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

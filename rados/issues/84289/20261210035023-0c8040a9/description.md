Environment:

* pool bench-rbd: replicated, size 1, min_size 1, pg_num 32. It was created back when only osd.0 existed.
* osd_heartbeat_grace 20 and osd_pool_default_read_lease_ratio 0.8 (the defaults)

@rados -p bench-rbd ls@ hung on this cluster and did not come back. All PGs had gone active+clean about ten seconds earlier.

<pre>
$ ceph health detail
...
[WRN] SLOW_OPS: 1 slow ops, oldest one blocked for 473 sec, osd.2 has slow ops

$ ceph -s
...
  data:
    pgs:     32 active+clean
             1  active+clean+laggy

$ ceph daemon osd.2 dump_blocked_ops
...
    "description": "osd_op(client.15447.0:7 2.c 2:30000000::::head [pgnls start_epoch 36 in=39b] snapc 0=[] ondisk+read+pgop+ignore_overlay+known_if_redirected+supports_pool_eio e36)",
    ...
    "flag_point": "waiting for readable",
...
</pre>

The cluster log had @PG 2.c marked LAGGY; acting [2]@, and osd.2 then logged this once a second:

<pre>
osd.2 ... : cluster [WRN] 1 slow requests (by type [ 'delayed' : 1 ] most affected pool [ 'bench-rbd' : 1 ])
</pre>

With debug_osd at 20, one second of osd.2's log held 103,000 RenewLease events, about 16,000 per PG per second. It had kept that up for 83 minutes, until I restarted the OSD.

<pre>
... pg[2.c( empty local-lis/les=35/36 n=0 ec=23/23 lis/c=35/35 les/c/f=36/36/0 sis=35) [2] r=0 lpr=36 crt=0'0 mlcod 0'0 active+clean+laggy] do_peering_event: epoch_sent: 36 epoch_requested: 36 RenewLease
... pg[2.c(...)] PeeringState::recalc_readable_until readable_until[_ub] 4961.367187500s (sent 4961.367187500s)
... pg[2.c(...)] recheck_readable still laggy (mnow 4961.367187500s >= readable_until 4961.367187500s)
</pre>

Six of the twelve PGs on osd.2 (2.1, 2.6, 2.c, 2.e, 2.12, 2.1e) were in this state. Only 2.c showed as laggy, because it was the first of them to receive an op.

@readable_interval@ in PeeringState starts out as zero, and only advance_map() reads the lease length from the config. A PG that is created in the OSD's current epoch and goes active without an osdmap advance in between therefore has a lease of length zero. renew_lease() sets @readable_until@ to now. The first op that reaches the primary finds the lease expired, marks the PG laggy and waits for a renewal that never extends the lease. schedule_renew_lease() then re-arms the timer with half of that length as the delay, which is zero, so the primary handles @RenewLease@ events back to back.

For this to happen, the PG has to be created in the OSD's current epoch. That is what OSD::handle_pg_create_info() does when the monitor or another OSD tells the primary about a PG it does not have yet: it initializes the PG and activates the map the PG was created in, but does not advance the map. The primary must also already have an up_thru for the current interval. Otherwise PeeringState::build_prior() asks for one, and the PG waits for the epoch that carries it. No other osdmap epoch may arrive before the PG is used either.

On my cluster it went like this:

# A cluster with one OSD, and the pool above.
# I added a second OSD, so about half of the PGs moved to it.
# I restarted osd.0 and added a third OSD, osd.2, at about the same time.
# All PGs went active+clean. Nothing changed the osdmap after that.
# @rados -p bench-rbd ls@

osd.2 came up in e35 and had its up_thru by e36 (ceph osd dump: up_from 35, up_thru 35). osd.0 still held those six PGs. It was in the middle of its restart, so it told osd.2 about them only once it was back, in e36. They were created in e36, did not need an up_thru, and e36 turned out to be the last epoch. The other six PGs of osd.2 already existed when e36 arrived, which is why advance_map() gave them a proper lease length.

I have not reproduced it on a cluster a second time. The unit test in the fix, PeeringStateTest.LeaseOfPgCreatedWithoutMapAdvance in unittest_peeringstate, fails without the fix and passes with it.

This does not happen often. The usual ways in which a PG comes into being all pass an osdmap advance before the PG can go active. A PG loaded when an OSD starts is not activated until the OSD has advanced its maps (PG::read_state()). A primary without an up_thru for the current interval
waits in WaitUpThru for the epoch that carries it. A new pool, or a larger pg_num, keeps its CREATING flag until its PGs are created, and clearing that flag is another epoch. What is left is a hand-over that comes late in an interval, like the one above.

A later osdmap epoch makes advance_map() read the length again, and the next renewal clears the laggy state. Restarting the OSD does that, so it works as a workaround.

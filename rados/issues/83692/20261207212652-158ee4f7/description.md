h3. Summary

If an OSD is marked down by the MON while it is running the purged_snaps scrub, it does not come back up until the scrub completes. In our environment, recovery took several hours in some cases.

The problem occurs as follows:

# The OSD is running the purged_snaps scrub. This runs synchronously within @OSD::tick()@.
# The MON marks the OSD down. This can happen, for example, due to a network failure.
# The OSD enters the @waiting_for_healthy@ state. In this state, the next @OSD::tick()@ call invokes @start_boot()@ to bring the OSD back up.
# However, the next @OSD::tick()@ call does not happen until the @OSD::tick()@ call described in step 1 completes.
# As a result, if the purged_snaps scrub takes a long time, the OSD stays down for that much longer.


h3. Code (v20.2.1)

* "OSD.cc:6380":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L6380 - @tick()@ calls @scrub_purged_snaps()@ and waits for it.
* "OSD.cc:6387":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L6387 - @tick()@ schedules its next call at the end of the current call.
* "OSD.cc:6352":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L6352 - in @waiting_for_healthy@, only @tick()@ calls @start_boot()@ again.

"main":https://github.com/ceph/ceph/blob/391a4f39b87/src/osd/OSD.cc#L6495 (391a4f39b87) has the same code.

h3. Reproduction

On a v20.2.1 test cluster with 3 OSDs, deployed with Rook:

# Set @debug_osd=10@ on osd.2 to log each @tick()@ call.
# Lower @osd_scrub_min_interval@ on osd.2 to make the purged_snaps scrub run more frequently.
# Wait until osd.2 logs @purged_snaps scrub starts@.
# Run @ceph osd down osd.2@. We ran it at 10:07:18.

The log below comes from two threads:

* @7f1ca75e3640@ runs @tick()@.
* @7f1c9d3a0640@ handles new osdmaps.

<pre>
10:06:47.481 7f1ca75e3640 tick
10:06:48.489 7f1ca75e3640 tick
10:06:49.525 7f1ca75e3640 tick
10:06:49.525 7f1ca75e3640 purged_snaps scrub starts
10:07:19.374 7f1c9d3a0640 map e1135 wrongly marked me down at e1135
10:07:19.406 7f1c9d3a0640 not healthy; waiting to boot
10:42:58.724 7f1ca75e3640 purged_snaps scrub ok
10:42:59.685 7f1ca75e3640 tick
10:42:59.685 7f1ca75e3640 start_boot
10:43:00.668 7f1c9d3a0640 state: booting -> active
</pre>

osd.2 logs @not healthy; waiting to boot@ because it has just re-registered its heartbeat peers and has no replies from them yet.

With @debug_osd=10@, osd.2 logs @tick@ about once a second, as the first three lines show. osd.2 logged no @tick@ line between 10:06:49 and 10:42:59. Meanwhile, it logged @tick_without_osd_lock@ 1964 times between 10:10 and 10:42. The first @tick()@ after @purged_snaps scrub ok@ calls @start_boot()@, and osd.2 becomes @active@ one second later.

h3. Impact

On our production cluster, which has many snapshots, the purged_snaps scrub takes about 2 to 3 hours. An OSD marked down during the purged_snaps scrub stayed down until the purged_snaps scrub ended.

h3. Related to #81592

#81592 is expected to make the purged_snaps scrub much faster. However, the purged_snaps scrub still blocks subsequent @tick()@ calls.

Our pools have many snapshots, so we expect the purged_snaps scrub to still take longer than our maximum acceptable OSD downtime (e.g., 10 minutes).

h3. Workaround

Restart the affected OSD. A restarted OSD boots without waiting for @tick()@:

* "OSD.cc:4063":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L4063 - @OSD::init()@ calls @start_boot()@.
* "OSD.cc:6989":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L6989 - @_is_healthy()@ checks heartbeat peers only in @waiting_for_healthy@. After the restart, the OSD is no longer in this state, so the check is skipped.
* "OSD.cc:6828":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L6828 - @start_boot()@ enters @preboot@ and asks the monitor for the osdmap versions. The monitor's reply, not @tick()@, leads to @_send_boot()@ ("OSD.cc:6898":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L6898).

In our test, the restarted OSD became @active@ about one second after @start_boot@. The thread IDs change after the restart:

* @7f0e775268c0@ runs @OSD::init()@.
* @7f0e6ca74640@ runs @tick()@.
* @7f0e62831640@ handles new osdmaps.

<pre>
15:26:14.570 7f0e775268c0 start_boot
15:26:15.163 7f0e6ca74640 purged_snaps scrub starts
15:26:15.588 7f0e62831640 state: booting -> active
</pre>

As the log shows, the purged_snaps scrub starts again from the beginning after the restart. The OSD records the purged_snaps scrub as done only when it finishes ("OSD.cc:7441":https://github.com/ceph/ceph/blob/v20.2.1/src/osd/OSD.cc#L7441), so any progress made during the interrupted purged_snaps scrub is lost.

h3. Possible fix

* Run the purged_snaps scrub outside @tick()@, for example in its own thread or work queue.
* Call @start_boot()@ while in the @waiting_for_healthy@ state, using a code path that is not blocked by the purged_snaps scrub.

h3. Summary

After upgrading a large cluster (1800 OSDs, 30 nodes, 6 racks, pool size=4, ~130 PGs/OSD) from Ceph 18.2.5 to 19.2.6, rebooting nodes within the same rack reliably causes a subset of PGs to get stuck in activating/peering for 60–150+ seconds (until i trigger a repeer). The primary never receives the expected acknowledgement (MInfoRec) from a rejoining replica OSD, and the replica never receives/processes the Activate event from the primary. There is no timeout or retry mechanism in this handshake, so the PG stays stuck until an unrelated OSDMap/interval change happens to restart peering, or until an operator manually issues ceph pg repeer <pgid>.

This was not observed on 18.2.5 nor 19.2.3 under the same reboot procedure; it appeared only after the upgrade to 19.2.6.

h3. Environment

Ceph 19.2.6 (Squid), upgraded from 19.2.3 and 18.2.5
1800 OSDs / 30 nodes / 6 racks, pool size=4, ~130 PGs/OSD
Reproduced across 3 independent incidents during planned rolling reboots of nodes in the same rack; each incident involved a different rejoining replica OSD (ruling out a single bad OSD/host)

h3. Symptom

ceph -s / ceph pg dump shows PGs stuck in activating (primary side) or peering for 60–150s+ (until I trigger a repeer) after one or more nodes in the rack reboots
ceph pg repeer <pgid> immediately unblocks the PG
h3. Root cause (confirmed via debug_osd=10 + debug_ms=1 on both primary and replica)

For one incident (pg 1.33a, primary osd.2170, rejoining replica osd.1563):

Primary (osd.2170) log:

<pre> ... activate peer osd.1563 ... uptodate, queueing in pending_activators ... Active: got notify from 1563, already have info from that osd, ignoring (repeated ~20+ times over the stuck window) ... exit Started/Primary/Active/Activating 149.849487 72 0.000892 </pre>
Replica (osd.1563) log — the OSD had just rebooted and was cycling through OSDMap epochs, but never transitioned out of Stray:

<pre> ... exit Started/Stray 153.606668 57 0.000402 ... (only 1 fulfill_info reply sent to a query; no Activate event processed for the entire window) ... enter Started/ReplicaActive (only happens ~2s later, after an unrelated interval reset) </pre>
The ~150s stuck duration on the primary matches almost exactly the ~153.6s the replica spent in Stray — strong evidence that the Activate message from the primary never reached, or was never processed by, the replica.

Code path (src/osd/PeeringState.cc, HEAD @ time of writing):

@PeeringState::Active::react(const MNotifyRec&)@ silently discards a notify if @peer_info.count(from)@ is already true ("already have info from that osd, ignoring") — no retry or resend is triggered.
@PeeringState::Active::react(const MInfoRec&)@ is what would normally set @peer_activated@ and eventually call @all_activated_and_committed()@ — this handler is never invoked for the affected replica during the stuck window because the underlying message apparently never arrives.
@PeeringState::ReplicaActive::react(const Activate&)@ (replica-side entry point that would move the PG out of @Stray@) is likewise never invoked during the stuck window.
There is no timeout anywhere in this handshake (unlike, e.g., recovery/backfill reservation, which has explicit timeout/retry paths).
h3. Suspected trigger: mass-reconnect storm at OSD boot

With debug_ms=1 enabled on the replica, the seconds right around the primary's "queueing in pending_activators" log line show a large burst of messenger-level churn as the just-rebooted OSD re-establishes connections to hundreds of peers simultaneously:

<pre> ... handle_existing_connection connection race detected, this connection loses to existing=... ... handle_read_frame_preamble_main read frame preamble failed r=-1 ... ms_handle_reset con ... session ... </pre>

(dozens of these for many different peer OSDs within the same second)

This is consistent with a race window during simultaneous connection re-negotiation for ~800 peers per rebooting OSD, in which a single peering message (the Activate instruction) can be lost or dropped without any error surfaced at the messenger layer.

h3. Why 19.2.6 and not 19.2.3?

The underlying peering handshake code (no timeout/retry in @PeeringState::Active@ / @ReplicaActive@) is unchanged and predates 19.2.3. However, several messenger-layer changes were backported into 19.2.4/19.2.5 that touch exactly the connection/feature-negotiation and shutdown paths involved here, and could plausibly have shifted timing enough to make this pre-existing race more likely to trigger:

"msg/async: Encode message once features are set" (https://github.com/ceph/ceph/pull/65624)
"memory lock issues causing hangs during connection shutdown" (https://github.com/ceph/ceph/pull/65785)
"msg: drain stack before stopping processors to avoid shutdown hang" (https://github.com/ceph/ceph/pull/64924)
"auth: msgr2 can return incorrect allowed_modes through AuthBadMethodFrame" (https://github.com/ceph/ceph/pull/65335)
We have not bisected against these specific commits; this is provided as context for maintainers who may recognize a connection to one of them.

h3. Workaround

Manual ceph pg repeer <pgid> unblocks affected PGs immediately, no data loss observed.
Staggering node reboots (fewer simultaneous reconnects per OSD) reduces — but does not eliminate — the trigger condition.
h3. Suggested fix

Add a timeout/retry to the primary-side Active state (or replica-side Stray/pending-activate handling) so that if the expected MInfoRec/Activate handshake does not complete within a bounded time, the primary re-sends the Activate message (or re-queries the replica) rather than waiting indefinitely.

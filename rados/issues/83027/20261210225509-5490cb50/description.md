A monitor re-created at an address that carried a monitor before may never join the quorum. @ProtocolV2::handle_existing_connection()@ rejects its connections as stale: a peer that still holds a STANDBY connection for that address remembers the old @global_seq@, while the new daemon starts its counter from scratch. The rejection does not tell the client what value it needs, and @RetryGlobalFrame@, the message that does, is only sent on the reconnect path. So the monitor probes forever.

This is still present in main (checked @1cbffd3fb16@, 2026-11-05).

h2. Observed on a production cluster

Tentacle 20.2.4 on Proxmox VE. During network maintenance two monitors were removed from their hosts and later re-created there with @ceph-mon --mkfs@, at the same addresses as before. They have never joined since; the daemons currently running were created on Nov 9 and have been in @probing@ since. A third monitor, re-created the same way on a third host during the same maintenance, joined within seconds.

With a minute of debug logging collected on the quorum leader, every connection attempt from the first stuck monitor produces this line (the leader and the stuck monitor are the only peers involved):

{{collapse(Log fragment from the leader)
<pre>
... handle_existing_connection this is a stale connection, ex_peer_global_seq=386905 > peer_global_seq=12960, stopping this connection.
</pre>
}}

We captured this for one of the two stuck monitors; the second shows the same symptoms, boot sync followed by endless probing, so we assume the same rejection. The store sync at boot does work, over connections to the quorum members that came up fresh on Nov 2 and hold no old state for the address. Afterwards the monitor never gets past probing. @MMonJoin@ goes to the leader specifically (@Monitor.cc@, @handle_probe_reply@, the "ready to join, but i'm not in the monmap" branch) over exactly the connection being rejected, so the join never lands. Plain TCP to port 3300 succeeds in both directions, so this is not a connectivity problem.

h2. Root cause

* @global_seq@ is per daemon, kept in memory only, and starts at zero (@AsyncMessenger.h@). It is never persisted, and monitors do not seed it from anywhere; @git grep global_seq -- src/mon/@ comes up empty. So every restart starts the counter over, and a peer that has been up for a long time is far ahead. In the log fragment above, 386905 against 12960.
* Monitor peers use @lossless_peer_reuse@ (@ceph_mon.cc@): lossy=false, standby=true, resetcheck=true. When such a connection faults, it moves to STANDBY and sits there with the old @peer_global_seq@ recorded on it (@ProtocolV2.cc@, the "going to standby" paths). Nothing reaps standby connections; @AsyncMessenger@ has no timeout for them. They go away when the peer completes a new handshake, on @mark_down@, or with the process.
* When the re-created monitor connects from the same address, @lookup_conn()@ in @_handle_client_ident()@ finds that standby connection and @handle_existing_connection()@ takes over. On main:
** the heuristic from "1bd8e0c7ab2":https://github.com/ceph/ceph/commit/1bd8e0c7ab2 ("client has clearly restarted") requires @exproto->state != READY && exproto->state != STANDBY@, so it does not fire for a standby remnant;
** the stale check, @exproto->peer_global_seq > peer_global_seq@, rejects the connection. It runs before the lossy check and before the cookie-based reset/reuse path that @resetcheck=true@ enables, so the restart is not handled that way either;
** the stale branch stops the connection and does nothing else. @handle_reconnect()@ answers the same situation with @RetryGlobalFrame(exproto->peer_global_seq)@, the client adopts the value in @handle_retry_global@ via @get_global_seq(retry.global_seq())@ and reconnects. Nothing equivalent exists for a fresh session. The client retries with seq+1 each round and never catches up.

Why the third monitor was spared is not visible in the logs we have; by the mechanism above it must have faced no peer holding an old entry for its address.

Two existing fixes look related but are not. "1bd8e0c7ab2":https://github.com/ceph/ceph/commit/1bd8e0c7ab2 ("msg/async: ProtocolV2: Speed up connection logic when peer restarts", first in v21.0.0) excludes READY and STANDBY existing connections and does not touch the stale branch. "df1105c1a8b":https://github.com/ceph/ceph/commit/df1105c1a8b (#71344, "msg/async: ProtocolV2::send_server_ident update ProtocolV2::global_seq") fixes how the server tracks its own @global_seq@ in @send_server_ident()@, a different inconsistency.

h2. Why an ordinary mon restart does not hit this

A monitor that restarts while still in the monmap does not depend on its own connections. The quorum has connections to every member, the restarted monitor accepts them as server, and those carry the traffic while its own reconnect attempts keep failing against the stale entry. 1bd8e0c7ab2 exists to shorten that window.

A monitor that is not in the monmap has no such fallback, because nothing dials it on its own. It stays isolated until the peers holding the stale entries restart, which matches the cluster above.

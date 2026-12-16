When two monitors are stopped at almost the same time, a MonClient whose session was on the first one can re-hunt and authenticate with the second one just before it exits. The client then keeps a dead session forever: hunting has finished, every message to the mon is lost, and nothing recovers until that same monitor comes back.

For an OSD this includes the one-shot MOSDAlive (up_thru request), so every PG it is primary for stays in Started/Primary/Peering/WaitUpThru.

Root cause:

# MonClient::handle_auth_done() adopts the pending connection as active_con and calls _finish_hunting() as soon as msgr2 authentication completes (AUTH_DONE), i.e. before the session handshake (CLIENT_IDENT / SERVER_IDENT) is done.
# The mon exits in that window. The lossy client connection faults in SESSION_CONNECTING. ProtocolV2::_fault() only stops a lossy connection and queues a reset outside the handshake states, so it keeps reconnecting with backoff instead. Reconnects are refused while the mon is down, so ms_handle_reset() is never delivered to MonClient.
# MonClient::tick()'s keepalive timeout does not fire either: it requires cur_con->has_feature(CEPH_FEATURE_MSGR_KEEPALIVE2), and peer features are only set in ProtocolV2::handle_server_ident(), which never ran.
# OSD::send_alive() is only called from queue_want_up_thru() (when a higher epoch is wanted) and from ms_handle_connect() on a new mon session, so the lost MOSDAlive is never resent.

Recovery only happens when the dead mon comes back: the next reconnect reaches auth, MonClient::get_auth_request() returns -ENOENT for active_con, ProtocolV2 stops the connection and queues a reset, and MonClient reopens the session.


Impact:

Any MonClient user (OSD, MDS, RGW, librados) can be left session-less until the dead mon returns. For OSDs: lost MOSDAlive, MOSDPGTemp, failure reports and beacons; PGs stuck in WaitUpThru; client I/O blocked.

Proposed fix:

MonClient::tick(): if active_con's connection has not been connected (is_connected() is false, i.e. msgr2 not READY) for longer than mon_client_ping_timeout, call _reopen_session(). This does not depend on peer features. A new session then triggers OSD::ms_handle_connect() -> send_alive().

Plus a dev-only injection, ms_inject_stall_server_ident: the server does not reply to CLIENT_IDENT from non-mon peers. This lets a qa/standalone test reproduce the zombie session deterministically:
# 3 mons; freeze mon.b; turn on the injection on mon.c
# start a client that knows only mon.b and mon.c, so it can only land on mon.c
# kill mon.c, unfreeze mon.b
# the client must get a session within 120s

Without the fix the client is stuck until client_mount_timeout; with the fix it re-hunts after mon_client_ping_timeout.

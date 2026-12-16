"ceph ping mon.X" to a monitor that is not in quorum gets no reply and fails after mon_client_ping_timeout (30 s) with "[errno 110] RADOS timed out (error calling ping_monitor)". Pings to monitors in quorum answer in about 0.2 s.

qa/workunits/mon/ping.py (added in 2013) tests exactly this. After "ceph daemon mon.X quorum exit" it expects "ceph ping mon.X" to answer with state "electing". It fails at that step. No suite runs ping.py, which is probably why nobody has noticed.

h3. Cause

mon.a's log (debug_mon 10) shows the client's connection being refused during the msgr2 auth handshake, before the ping is sent:

<pre>
mon.a@0(electing) e1 handle_auth_request con 0x560760bec900 (start) method 2 payload 22
mon.a@0(electing).auth v2 _assign_global_id inactive (num_mon 0 rank 0)
mon.a@0(electing) e1 handle_auth_request failed to assign global_id
mon.a@0(electing) e1 ms_handle_reset 0x560760bec900 -
</pre>

AuthMonitor::_assign_global_id() returns 0 while the monitor has no quorum rank, so Monitor::handle_auth_request() fails the connection. MonClient::ping_monitor() reconnects and gets the same answer until the timeout. Over msgr1 a ping could arrive before any MAuth (Monitor::_ms_dispatch() still lets CEPH_MSG_PING through as a first message), which is presumably how this used to work.

h3. Reproduce

* Start 3 monitors (msgr2, cephx or auth none; no OSDs needed).
* ceph daemon mon.a quorum exit
* Wait for quorum_names to be [b, c]; mon.a's mon_status shows "electing".
* ceph ping mon.a: times out after 30 s. ceph ping mon.b: answers at once.

Or run qa/workunits/mon/ping.py against a 3-monitor cluster.

h3. Checked

* Same result with auth none and with cephx (client with a key), so it is not about keys.
* Same result with a client built without PR 72742 (the recent ping_monitor() keyring change), so it is not from that PR.
* Monitors built from main at 2079104b57c plus PR 72742 (no monitor-side change in that PR).
* A cluster with msgr1 bound as well behaved the same, but the client still connected over v2, so the msgr1 path was not tested.

Either an out-of-quorum monitor should accept a connection that only pings, or, if that is no longer intended, ping.py's out-of-quorum step should go. Either way ping.py could then join a suite.

Raised by Claude Code

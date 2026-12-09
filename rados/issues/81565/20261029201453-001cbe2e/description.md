<pre>
Monitor::handle_auth_request() can use a MonSession after it has been freed by a
concurrent ms_handle_reset(), crashing ceph-mon.

In the new-session branch of handle_auth_request() (src/mon/Monitor.cc on main):

    s = new MonSession(con);                 // nref == 1
    s->auth_handler = auth_handler.release();
    con->set_priv(RefCountedPtr{s, false});  // adopt the ref: connection is now the SOLE owner
    dout(20) << __func__ << ": starting session: " << *s << dendl;
    r = s->auth_handler->start_session(...);  // s used after the connection owns the only ref

RefCountedPtr{s, false} adopts the single reference from `new` without incrementing, so after
set_priv the connection's priv holds the only reference to the session and the local `s` owns
nothing. The function then keeps using `s` (the dout, start_session, the later s->authenticated
check and ms_handle_fast_authentication).

handle_auth_request runs on an msgr-worker thread, and ProtocolV2::_handle_auth_request unlocks the
connection lock across the call. When the monitor shuts down (SIGTERM/SIGINT -> Monitor::shutdown
-> messenger->shutdown -> mark_down_all), every connection, including one that is still
authenticating, is stopped from the shutdown thread and a reset is queued for it. The dispatch
thread then runs Monitor::ms_handle_reset(), which does s->con->set_priv(nullptr) and, because the
monitor is shutting down, returns at once. Dropping its own reference destroys the MonSession, and
~MonSession deletes the auth_handler. ms_handle_reset never takes auth_lock, and it drops the
connection's reference before it takes any lock, so nothing serialises that free against the
concurrent handle_auth_request.

Only a client that already has a global_id (a reconnecting daemon) can reach this window during
shutdown, because Monitor::shutdown() first stops global_id assignment, and the window ends at
mark_down_all, so the race is narrow. The other cross-thread mark_down_all, in bootstrap on a rank
change, is currently safe only through lock ordering (bootstrap holds Monitor::lock while it waits
for auth_lock, and the non-shutdown ms_handle_reset waits for Monitor::lock).

The worker thread then uses the freed session and auth_handler in start_session, and ceph-mon
crashes.

The more-input branch of the same function already guards against this ("this can happen if the
async ms_handle_reset event races with the unlocked call into handle_auth_request") by holding the
reference in a function-scope RefCountedPtr; the new-session branch does not.

Observed once in a teuthology run of rados:thrash-erasure-code-stretch: ceph-mon SIGSEGV 12 ms
after SIGTERM in thread msgr-worker-2, with the faulting PC in the heap (a call through a freed
object), no assert. Log order before the fault: handle_auth_request start on a connection, the
connection stopped, ms_handle_reset on the dispatch thread, start_session, then the fault.
ceph version 21.3.0-3307-gee322620 (main). The code is unchanged on current main.

Confirmed with a temporary local check, not part of the fix: aborting the mon whenever the
connection held the only reference to the new session right after set_priv fired on the first
client authentication without the fix, and never with it.

Fix: hold a reference to the MonSession in handle_auth_request's function-scope RefCountedPtr across
the window, mirroring the existing more-input branch.
</pre>

Over msgr2 a client authenticates before the session handshake. MonClient::handle_auth_done() sets active_con at AUTH_DONE, but calls _finish_auth() only once a monmap has arrived, which a client connecting for the first time doesn't have yet. If the mon then refuses the session at identification (IDENT_MISSING_FEATURES), for example because the client lacks a feature the OSDMap requires, such as CRUSH_MSR after an MSR rule is created, the client reconnects and is refused over and over.

When authenticate() times out while active_con happens to be set, it returns authenticate_err, which is still 1 ("in progress"):

* get_monmap_and_config() doesn't treat 1 as an error. It waits for a monmap, logs "failed to get config" and tries again, up to 10 times.
* RadosClient::connect() logs "authentication error (1) Operation not permitted" and returns +1. C callers that test rados_connect() for a negative value take that as success. libcephfs Client::authenticate() accepts it as well.

Seen with released clients (Octopus to Reef) against a cluster with an MSR rule: the ceph CLI ran for 11 times client_mount_timeout and rados for 21 times (about 55 and 105 minutes with the default 300 s), then failed with "(1) Operation not permitted". The code has been like this since Nautilus.

Fix: authenticate() waits for _finish_auth() as well, and succeeds only when it reports no error. Measured with client_mount_timeout 10 and a client refused at identification: rados took 210 s and ceph -s 110 s, both ending in "Operation not permitted"; with the fix both fail after 10 s with ETIMEDOUT.

Found while working on the msgr2 extended features design: https://github.com/ceph/ceph/pull/73604

Raised by Claude Code (https://claude.com/claude-code).

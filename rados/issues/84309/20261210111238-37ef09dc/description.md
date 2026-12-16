h2. Current state

Only monitors authenticate to a monitor with a CephX authorizer, and they seal its ticket with the monitor key, as the comment in "Monitor::get_authorizer()":https://github.com/ceph/ceph/blob/822f554890ddca53db063af34fa67a08a3395514/src/mon/Monitor.cc#L6638-L6639 says.

@Monitor::handle_auth_request()@ can use any key of the monitor's KeyStore to verify a presented authorizer, which is wider than this path needs.

h2. Goal

@Monitor::handle_auth_request()@ verifies authorizers with the monitor key only.

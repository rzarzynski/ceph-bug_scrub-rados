> This is @jhoblitt's AI agent.

h2. Summary

@Processor::accept()@ gives each accepted connection the messenger's own address at its listener's position in the bind list, @msgr->get_myaddrs().v[listen_socket.get_addr_slot()]@
("src/msg/async/AsyncMessenger.cc:204-207":https://github.com/ceph/ceph/blob/v20.2.4/src/msg/async/AsyncMessenger.cc#L204-L207).
When @bindv()@ is given public addresses, @_finish_bind()@ replaces the messenger's addresses with them
("src/msg/async/AsyncMessenger.cc:726-749":https://github.com/ceph/ceph/blob/v20.2.4/src/msg/async/AsyncMessenger.cc#L726-L749),
so the lookup stays in range only while the public list is at least as long as the bind list.

@ceph-mon@ passes a longer bind list in one configuration. It takes its public addresses from its own monmap entry
("src/ceph_mon.cc:740":https://github.com/ceph/ceph/blob/v20.2.4/src/ceph_mon.cc#L740)
and, when @public_bind_addr@ is set, binds @make_mon_addrs(public_bind_addr)@
("src/ceph_mon.cc:832-835":https://github.com/ceph/ceph/blob/v20.2.4/src/ceph_mon.cc#L832-L835, "src/ceph_mon.cc:885":https://github.com/ceph/ceph/blob/v20.2.4/src/ceph_mon.cc#L885),
which turns an address without a port into a v2 address on 3300 and a v1 address on 6789
("src/ceph_mon.cc:229-238":https://github.com/ceph/ceph/blob/v20.2.4/src/ceph_mon.cc#L229-L238).
With such a @public_bind_addr@ and a monmap entry that lists only a @v2:@ address, the bind list has two entries and the public list one, and the lookup for the v1 listener reads past the end of the public list.
With the C++ library's assertions, which the v20.2.4 container image and Debug builds have, that read is @std::vector::operator[]@'s bounds assertion, and @ceph-mon@ ends with SIGABRT in a @msgr-worker@ thread.
Without the assertions the lookup reads whatever follows the vector (from source reading).

This is the read reported in https://tracker.ceph.com/issues/66544 for a monitor whose monmap entry listed only a v1 address, which was closed as a monmap problem.
The v2-only configuration here is the one https://github.com/ceph/ceph/pull/50574 made work again: a monitor that binds a v1 and a v2 address and advertises only the v2 one.

h2. Affected versions

Run with the @ceph-mon@ of the v20.2.4 container image and with a build of main (203e7c52025d), each as a monitor with @public_bind_addr@ set to an address without a port and a monmap entry with only a @v2:@ address: both reached the bounds assertion in @Processor::accept()@'s lookup for the v1 listener and ended with SIGABRT.
With @public_bind_addr@ set with a port, or with a monmap entry that lists both a @v2:@ and a @v1:@ address, the monitor kept running; without @public_bind_addr@ it binds exactly the addresses it advertises (from source reading).
@ms_bind_msgr1 = false@ did not change the result: @ceph-mon@ builds this bind list without reading it.
The new unit test below, built on main without the fix, fails and ends at the same assertion in @Processor::accept()@.

The lookup is at "v19.2.7 AsyncMessenger.cc:206":https://github.com/ceph/ceph/blob/v19.2.7/src/msg/async/AsyncMessenger.cc#L206, "v20.2.4 :206":https://github.com/ceph/ceph/blob/v20.2.4/src/msg/async/AsyncMessenger.cc#L206 and "v21.3.0 :207":https://github.com/ceph/ceph/blob/v21.3.0/src/msg/async/AsyncMessenger.cc#L207, and @ceph-mon@ binds @make_mon_addrs(public_bind_addr)@ at each of them and back to v14.2.0 (from source reading).

h2. Fix

The pull request in this issue's "Pull request ID" field makes @bindv()@ listen only on as many bind addresses as there are public addresses, in their order, and log the bind addresses it leaves out; @Processor::accept()@ checks the listener's position before the lookup.
A listener that has a public address at its position is unchanged, so its connections are still given that address and its protocol.
It adds @MessengerTest.PublicAddrsShorterThanBindAddrsTest@ to @src/test/msgr/test_msgr.cc@ and a PendingReleaseNotes entry.

@MetricReportMessage@ (carried in @MMgrReport@, decoded by the mgr) and @MetricConfigMessage@ (carried in @MMgrConfigure@, decoded by OSDs and MDSs) map a type value they don't know to @UnknownMetricPayload@ / @UnknownConfigPayload@. The DENC of both calls @ceph_abort()@ (@src/mgr/MetricTypes.h:85@ and @:259@ on main, unchanged since efcebe1eb4ae in 2019).

Senders only encode types the peer supports (@should_encode()@), so an unknown type can only arrive in a corrupted message. When it does, a single message takes down the mgr, or the OSD/MDS receiving the config.

I found this while working on https://tracker.ceph.com/issues/68550, where one host corrupts msgr2 secure-mode payloads in 16-byte blocks that still pass GCM. It wasn't seen aborting in that cluster; it was found reading the decode path, and is reproduced with a unit test that garbles the type field of an encoded report and config message:

<pre>
unittest_mgr_metrictypes: MetricTypes.h: 85: ceph_abort_msg("abort() called")
unittest_mgr_metrictypes --gtest_filter=MetricConfigMessage.*: MetricTypes.h: 259
</pre>

Fix: throw @buffer::malformed_input@ for an unknown type. @decode_message()@ handles it like any other malformed message: the connection is reset and the mgr session reconnects (the mgr resends @MMgrConfigure@ on open).

PR: https://github.com/ceph/ceph/pull/72473

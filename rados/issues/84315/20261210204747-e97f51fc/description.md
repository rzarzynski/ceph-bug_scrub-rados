h2. Current state

When a peer connects to a messenger that already has a session for the address the peer sends, the new connection resumes or replaces that session. This holds for msgr1 and msgr2, see the "lookup in msgr2":https://github.com/ceph/ceph/blob/e4cd1ff25e4e4eca7ad84735e17546f7cbaa9590/src/msg/async/ProtocolV2.cc#L2499-L2500.

The session is looked up by the address alone. The entity of the peer is not part of the lookup.

h2. Goal

A connection resumes or replaces an existing session only if its entity matches the peer of that session.

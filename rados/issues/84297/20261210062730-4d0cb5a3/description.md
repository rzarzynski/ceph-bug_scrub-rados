h2. Current state

A @CEPHX_GET_PRINCIPAL_SESSION_KEY@ request asks the monitor for service tickets (OSD, MDS, MGR) and carries the auth ticket of the entity, as "doc/dev/cephx.rst":https://github.com/ceph/ceph/blob/417e42094ffa26b8c3630fcbdd47f3344c37f144/doc/dev/cephx.rst#L193-L227 describes. Two places in this path are looser than the protocol needs.

* The handler can use any key of the KeyServer to unlock the presented ticket, not only the rotating AUTH keys that seal auth tickets.
* @KeyServerData::get_caps()@ resets @allow_all@ but leaves the caps string untouched when the entity has no caps for the requested service type, so the result depends on what the caller passed in.

h2. Goal

The handler unlocks the presented ticket with the rotating AUTH keys only, and @get_caps()@ returns the caps stored for the given entity and service type, or none.

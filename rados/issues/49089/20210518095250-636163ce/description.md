Currently, we use Messenger::ms_can_fast_dispatch to verfiy Message whether support reencode. Now we add a new api of Message to support

Why MOSDMap can't support reencode: in MOSDMap::encode_payload, it clear data in
https://github.com/ceph/ceph/blob/master/src/messages/MOSDMap.h#L116
https://github.com/ceph/ceph/blob/master/src/messages/MOSDMap.h#L139.
So it can't reencode.

But for other message, we can reencode. So we add new func to support reencode.

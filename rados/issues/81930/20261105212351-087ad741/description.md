A MonMap update that changes the elector’s disallowed leaders can initiate an election while Monitor::refresh_from_paxos() is still applying committed state. This interrupts successful command completion, even though the operation has already committed.

MonmapMonitor::update_from_paxos() calls notify_new_monmap(true), which allows set_elector_disallowed_leaders() to initiate an election immediately. The election calls Monitor::_reset(), restarting the Paxos services and completing outstanding commit waiters with -EAGAIN.

Since commit a2230c9b0d2 (“mon: complete wait_for_commit after all services apply”), successful commit waiters run from post_refresh(). The election therefore resets those waiters before they can acknowledge the committed operation.

For a command forwarded through a peon, redispatch can then discard the request because it belongs to an older election epoch. The peon resends its outstanding request after quorum reforms.

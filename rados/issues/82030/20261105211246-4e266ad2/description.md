OSD code contains several comments indicating code should be removed after Reef/Umbrella which all concern support for weighted priority queue scheduling which has been superseded by mclock scheduling. 

I don't think we've managed to convince the community yet that mclock can be used as a replacement for weighted priority queue in all scenarios, so it feels premature to go and delete support for weighted priority queue.

Either we should decide that we are getting rid of weighted priority queue and make sure mclock handles all the corner cases, or we should decide to support both and fix the comments in the code so we don't go and delete the code.

There are 9 places in the code to fix:

<pre>
osd_types.cc:
uint64_t PushReplyOp::cost
uint64_t PullOp::cost

PeeringState.h
int get_recovery_op_priority

PrimaryLogPG.cc
uint64_t PrimaryLogPG::recover_backfill
# 3 occurrences

OSD.cc
void OSDService::queue_recovery_context
void OSDService::queue_for_snap_trim
void OSDService::_queue_for_recovery

</pre>

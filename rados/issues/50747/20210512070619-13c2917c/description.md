On nautilus we have been observing an issue when an EC pg is in active+backfill_unfound+degraded state (which happens when unfound objects are detected during backfill), and a non-primary osd for this pg is restarted, the state is changed to 'active+clean' after the restart and information about unfound objects is lost.

This issue does not observe for a post-nautilus osd. See https://tracker.ceph.com/issues/50351 for more details and steps to reproduce.

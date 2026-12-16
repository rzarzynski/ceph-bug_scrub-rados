In the field this issue comes up very often. It is quite disruptive because PGs are stuck in activating state and the workaround is difficult to find. 

Here is an example of how this can go wrong:

> Yesterday I ran into a problem that seems like it could be a bug.  When adding 9 new systems with 12x 18TB HDDs to an existing cluster with 80 systems with 5x 4TB HDDs I starting getting PGs stuck in activating even when bringing in the OSDs with a CRUSH weight of 2.  According to the logs this is why they were stuck:
> 2024-04-30T14:30:31.026-0700 7f85f89a7700  1 osd.15 1425620 maybe_wait_for_max_pg withhold creation of pg 24.12df: 750 >= 750
> 2024-04-30T14:30:31.027-0700 7f85f89a7700  1 osd.15 1425620 maybe_wait_for_max_pg withhold creation of pg 36.15f: 750 >= 750
> 2024-04-30T14:30:31.034-0700 7f85f81a6700  1 osd.15 1425620 maybe_wait_for_max_pg withhold creation of pg 24.26a4: 750 >= 750
> 2024-04-30T14:30:31.034-0700 7f85f81a6700  1 osd.15 1425620 maybe_wait_for_max_pg withhold creation of pg 24.2c17: 750 >= 750
> The problem is that these new drives aren't close to having 750 PGs yet.  The existing drives have around 150 PGs each and the new drives might have seen upwards of 250 PGs, but not 750.  This is the first expansion we've done on a cluster that has been upgraded to 16.2.15.

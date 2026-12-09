This feature would identify a false network ping warning which might occur with a very busy ceph-osd(s).

The monitor could collect load averages from hosts somehow and report health warnings if necessary

The hard part is knowing when a warning is necessary.  Also, are hosts in the crush map? If not, how do we identify which averages coming from our various daemons are relevant and how do we report the warning.

Maybe each ceph-osd report its own health in terms of client load instead?  And forget about daemons.  Just identify too slow client responses.  Each OSD could warn if it can't provide some level of client performance.

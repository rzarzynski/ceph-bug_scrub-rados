I noticed the "mon_outside_quorum' metric always returns "0", despite if there are mons outside quorum or not:

ceph_cluster_stats,fsid=fsid-here,type_instance=mon_outside_quorum
> value=0i 1525173805588164096

I asked Wido den Hollander about it, he debugged the ceph "telegraf" mgr but he told me he receives an empty list. This indicates a bug in the mgr code itself, and / or the monitor code.

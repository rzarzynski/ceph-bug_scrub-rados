We have cluster running on 14.2.13 (some osd's are on 14.2.9, they are on Debian). Cluster is in active+clean state, are OSDs are up. 
We can't get it to trim osdmaps:

root@monb01:~# ceph report | jq .osdmap_first_committed
report 1115531697
67114
root@monb01:~# ceph report | jq .osdmap_last_committed
report 2573211981
72592
root@monb01:~#

We did setup 'require_min_compat_client luminous' and 'require_osd_release nautilus'
I tried to find similar bugs but it was either dead OSD, missing 'require_osd_release' or fixed by restarting MON's. We tried all that without success.
There's also our post on ceph-users: https://lists.ceph.io/hyperkitty/list/ceph-users@ceph.io/thread/ROINIUNPI36Z24YWGAYF6ZZB7LMQ6EZE/

We consider it as bug because our cluster died due to the issue few days ago, and we had to add "osd_map_cache_size = 5000" to ceph.conf on all OSD nodes as a temporary solution.

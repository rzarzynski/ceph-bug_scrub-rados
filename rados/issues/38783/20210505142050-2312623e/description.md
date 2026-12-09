<pre>
[root@ceph-mon1001 ~]# ceph health detail
HEALTH_WARN 1 pools have many more objects per pg than average
MANY_OBJECTS_PER_PG 1 pools have many more objects per pg than average
    pool images.rgw.buckets.data objects per pg (97733) is more than 12.5621 times cluster average (7780)
</pre>

Tried to get rid of it by changing mon_pg_warn_max_object_skew setting to -1, 0 or 100000 but warning still in place.

<pre>
[root@ceph-mon1001 ~]# ceph --admin-daemon=/var/run/ceph/cluster1-mon.ceph-mon1001.asok config get mon_pg_warn_max_object_skew
{
    "mon_pg_warn_max_object_skew": "0.000000"
}
</pre>

Tried via config file, ejecting with ceph tell mon.*, restarted mons, nothing helped.

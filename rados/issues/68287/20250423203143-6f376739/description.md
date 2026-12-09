Description: rados/thrash-old-clients/{0-distro$/{centos_9.stream} 0-size-min-size-overrides/3-size-2-min-size
             1-install/quincy backoff/normal ceph clusters/{openstack three-plus-one} d-balancer/on
             mon_election/connectivity msgr-failures/fastclose rados thrashers/pggrow thrashosds-health

<pre>
2024-09-10T20:10:00.403 INFO:journalctl@ceph.mon.a.smithi007.stdout:Sep 10 20:10:00 smithi007 ceph-mon[27285]: Health check failed: 1 cache pools are missing hit_sets (CACHE_POOL_NO_HIT_SET)
2024-09-10T20:10:00.403 INFO:journalctl@ceph.mon.a.smithi007.stdout:Sep 10 20:10:00 smithi007 ceph-mon[27285]: from='client.? 172.21.15.7:0/1298839273' entity='client.admin' cmd='[{"prefix": "osd tier cache-mode", "pool": "cache", "mode": "writeback"}]': finished
2024-09-10T20:10:00.403 INFO:journalctl@ceph.mon.a.smithi007.stdout:Sep 10 20:10:00 smithi007 ceph-mon[27285]: osdmap e97: 12 total, 12 up, 12 in
2024-09-10T20:10:00.403 INFO:journalctl@ceph.mon.a.smithi007.stdout:Sep 10 20:10:00 smithi007 ceph-mon[27285]: from='client.? 172.21.15.7:0/2117608136' entity='client.admin' cmd={"prefix": "osd tier set-overlay", "pool": "base", "overlaypool": "cache"} : dispatch
2024-09-10T20:10:00.403 INFO:journalctl@ceph.mon.a.smithi007.stdout:Sep 10 20:10:00 smithi007 ceph-mon[27285]: Health detail: HEALTH_WARN 1 cache pools are missing hit_sets; noscrub flag(s) set; 1 pool(s) do not have an application enabled

</pre>
The health check clears later: 
<pre>
2024-09-10T20:10:02.362 INFO:journalctl@ceph.mon.a.smithi007.stdout:Sep 10 20:10:02 smithi007 ceph-mon[27285]: Health check cleared: CACHE_POOL_NO_HIT_SET (was: 1 cache pools are missing hit_sets)
</pre>

Probably needs an addition in ignorelist

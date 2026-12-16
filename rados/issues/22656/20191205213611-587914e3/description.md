<pre>
"2018-01-10 05:23:16.696161 osd.4 osd.4 172.21.15.43:6805/26441 370 : cluster [ERR] 3.2 scrub stat mismatch, got 46/46 objects, 1/1 clones, 21/21 dirty, 0/0 omap, 0/0 pinned, 1/1 hit_set_archive, 7/7 whiteouts, 110208381/111851830 bytes, 262/262 hit_set_archive bytes." in cluster log
</pre>
/a/yuriw-2018-01-09_21:50:35-rados-wip-yuri2-testing-2018-01-09-1813-distro-basic-smithi/2050969

rados/thrash/{0-size-min-size-overrides/2-size-2-min-size.yaml 1-pg-log-overrides/normal_pg_log.yaml backoff/normal.yaml ceph.yaml clusters/{fixed-2.yaml openstack.yaml} d-balancer/upmap.yaml msgr-failures/fastclose.yaml msgr/async.yaml objectstore/bluestore.yaml rados.yaml rocksdb.yaml thrashers/morepggrow.yaml thrashosds-health.yaml workloads/cache-pool-snaps.yaml}

(Saw this yesterday on another run, too)

https://pulpito.ceph.com/yuriw-2026-06-27_19:38:02-upgrade-squid-release-distro-default-trial/320362
<pre>
"2026-06-28T02:00:00.000125+0000 mon.a (mon.0) 6855 : cluster [WRN] [WRN] CACHE_POOL_NO_HIT_SET: 1 cache pools are missing hit_sets" in cluster log
</pre>

Straightforward ignorelist addition since cache tiering is deprecated.

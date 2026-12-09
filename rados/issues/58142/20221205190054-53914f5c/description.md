<pre><code class="text">
rados/upgrade/nautilus-x-singleton/{0-cluster/{openstack start} 1-install/nautilus 2-partial-upgrade/firsthalf 3-thrash/default 4-workload/{rbd-cls rbd-import-export readwrite snaps-few-objects} 5-workload/{radosbench rbd_api} 6-finish-upgrade 7-pacific 8-workload/{rbd-python snaps-many-objects} bluestore-bitmap mon_election/connectivity thrashosds-health ubuntu_18.04}
</code></pre>


<pre><code class="text">
2022-11-30T17:35:00.678 INFO:tasks.ceph:Still waiting for all pgs to be scrubbed.
2022-11-30T17:35:06.710 INFO:tasks.ceph.osd.8.smithi161.stderr:2022-11-30T17:35:06.701+0000 7f099cecb700 -1 log_channel(cluster) log [ERR] : 5.1a deep-scrub : stat mismatch, got 4/4 objects, 0/0 clones, 0/0 dirty, 0/0 omap, 0/0 pinned, 4/4 hit_set_archive, 0/0 whiteouts, 7746/0 bytes, 0/0 manifest objects, 7746/7746 hit_set_archive bytes.
2022-11-30T17:35:06.711 INFO:tasks.ceph.osd.8.smithi161.stderr:2022-11-30T17:35:06.701+0000 7f099cecb700 -1 log_channel(cluster) log [ERR] : 5.1a deep-scrub 1 errors
2022-11-30T17:35:11.453 INFO:tasks.ceph.mon.a.smithi062.stderr:2022-11-30T17:35:11.441+0000 7f5315725700 -1 log_channel(cluster) log [ERR] : Health check failed: 1 scrub errors (OSD_SCRUB_ERRORS)
2022-11-30T17:35:11.454 INFO:tasks.ceph.mon.a.smithi062.stderr:2022-11-30T17:35:11.441+0000 7f5315725700 -1 log_channel(cluster) log [ERR] : Health check failed: Possible data damage: 1 pg inconsistent (PG_DAMAGED)
</code></pre>


Pacific:
/a/yuriw-2022-11-28_16:28:53-rados-wip-yuri-testing-2022-11-18-1500-pacific-distro-default-smithi/7094527/

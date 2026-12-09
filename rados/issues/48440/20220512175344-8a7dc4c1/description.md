<pre>
2020-12-02T13:33:52.453 INFO:tasks.ceph.mon.b.smithi086.stderr:2020-12-02T13:33:52.450+0000 7ff7b5812700 -1 log_channel(cluster) log [ERR] : scrub mismatch
2020-12-02T13:33:52.453 INFO:tasks.ceph.mon.b.smithi086.stderr:2020-12-02T13:33:52.450+0000 7ff7b5812700 -1 log_channel(cluster) log [ERR] :  mon.0 ScrubResult(keys {logm=84,mds_health=2,mds_metadata=1,mdsmap=10,mgr=3} crc {logm=538675608,mds_health=2913574006,mds_metadata=3045289814,mdsmap=1336244371,mgr=2886239726})
2020-12-02T13:33:52.454 INFO:tasks.ceph.mon.b.smithi086.stderr:2020-12-02T13:33:52.450+0000 7ff7b5812700 -1 log_channel(cluster) log [ERR] :  mon.1 ScrubResult(keys {logm=84,mds_health=2,mds_metadata=1,mdsmap=10,mgr=3} crc {logm=2008845055,mds_health=2913574006,mds_metadata=3045289814,mdsmap=1336244371,mgr=2886239726})
</pre>

From: /ceph/teuthology-archive/pdonnell-2020-12-02_07:09:18-fs-wip-pdonnell-testing-20201202.050726-distro-basic-smithi/5675077/teuthology.log

Monitor thrashing with the ffsb workload.

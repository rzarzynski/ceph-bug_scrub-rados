/a/nmordech-2026-05-07_14:43:36-upgrade-wip-nmordech-testing-20260507.065818-distro-default-trial/198103/


<pre>
2026-05-07T15:08:33.924 INFO:journalctl@ceph.osd.1.trial042.stdout:May 07 15:08:33 trial042 ceph-e3cdac25-4a25-11f1-8e60-d404e6e7d460-osd-1[105148]: 2026-05-07T15:08:33.486+0000 7facba1d78c0 -1 Falling back to public interface
2026-05-07T15:08:33.925 INFO:journalctl@ceph.mon.a.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[94705]: pgmap v35: 105 pgs: 33 peering, 2 stale+active+clean, 70 active+clean; 583 KiB data, 218 MiB used, 5.5 TiB / 5.5 TiB avail
2026-05-07T15:08:33.925 INFO:journalctl@ceph.mon.a.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[94705]: Health check failed: Reduced data availability: 8 pgs inactive, 12 pgs peering (PG_AVAILABILITY)
2026-05-07T15:08:33.925 INFO:journalctl@ceph.mon.a.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[94705]: osdmap e71: 8 total, 7 up, 8 in
2026-05-07T15:08:33.925 INFO:journalctl@ceph.mon.a.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[94705]: from='mgr.25064 10.20.193.42:0/972905147' entity='mgr.y'
2026-05-07T15:08:33.925 INFO:journalctl@ceph.mon.a.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[94705]: from='mgr.25064 10.20.193.42:0/972905147' entity='mgr.y'
2026-05-07T15:08:33.925 INFO:journalctl@ceph.mon.a.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[94705]: from='mgr.25064 10.20.193.42:0/972905147' entity='mgr.y' cmd={"prefix": "config dump", "format": "json"} : dispatch
2026-05-07T15:08:33.926 INFO:journalctl@ceph.mon.c.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[97096]: pgmap v35: 105 pgs: 33 peering, 2 stale+active+clean, 70 active+clean; 583 KiB data, 218 MiB used, 5.5 TiB / 5.5 TiB avail
2026-05-07T15:08:33.926 INFO:journalctl@ceph.mon.c.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[97096]: Health check failed: Reduced data availability: 8 pgs inactive, 12 pgs peering (PG_AVAILABILITY)
2026-05-07T15:08:33.926 INFO:journalctl@ceph.mon.c.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[97096]: osdmap e71: 8 total, 7 up, 8 in
2026-05-07T15:08:33.926 INFO:journalctl@ceph.mon.c.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[97096]: from='mgr.25064 10.20.193.42:0/972905147' entity='mgr.y'
2026-05-07T15:08:33.926 INFO:journalctl@ceph.mon.c.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[97096]: from='mgr.25064 10.20.193.42:0/972905147' entity='mgr.y'
2026-05-07T15:08:33.926 INFO:journalctl@ceph.mon.c.trial042.stdout:May 07 15:08:33 trial042 ceph-mon[97096]: from='mgr.25064 10.20.193.42:0/972905147' entity='mgr.y' cmd={"prefix": "config dump", "format": "json"} : dispatch
2026-05-07T15:08:34.027 INFO:journalctl@ceph.mon.b.trial047.stdout:May 07 15:08:33 trial047 ceph-mon[87154]: pgmap v35: 105 pgs: 33 peering, 2 stale+active+clean, 70 active+clean; 583 KiB data, 218 MiB used, 5.5 TiB / 5.5 TiB avail
2026-05-07T15:08:34.027 INFO:journalctl@ceph.mon.b.trial047.stdout:May 07 15:08:33 trial047 ceph-mon[87154]: Health check failed: Reduced data availability: 8 pgs inactive, 12 pgs peering (PG_AVAILABILITY)
2026-05-07T15:08:34.027 INFO:journalctl@ceph.mon.b.trial047.stdout:May 07 15:08:33 trial047 ceph-mon[87154]: osdmap e71: 8 total, 7 up, 8 in
</pre>

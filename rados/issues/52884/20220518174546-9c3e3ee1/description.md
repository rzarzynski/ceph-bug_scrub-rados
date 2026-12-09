Reproduce:
(1) ceph cluster not running any client IO
(2) only ceph osd in osd.14 operation ( add new osd to cluster)

Reason:
(1) There is no data on the new OSD, it is empty OSD;
(2) The new OSD requires a full copy from primary OSD;
(3) If primary OSD's PGlog entries count < osd_min_pg_log_entries(3000), /// this is the case important point
The primary OSD thinks the new OSD can recovery by PGlog
(4) primary OSD send PGlog to new OSD,
(5) new OSD receive PGlog, it has two ways to handle these PGlog:
 /// one way is backfill, directly claim pglog
 /// one way is recovery, loop pglog to merge
(6) The recovery way(loop pglog to merge ) average handle latency is 109ms
The backfill way(directly claim pglog) average handle latency is 14ms

(7) So we should use backfill instead of recovery for add new OSD

Signed-off-by: Jianwei Zhang jianwei1216@qq.com

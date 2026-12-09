As per the implementation of convergence factor the fractional part resulting from the calculation should be excluded

<pre>
[root@ceph-vipin-upstream-7zslai-node6 ~]# ceph tell mon.ceph-vipin-upstream-7zslai-node1-installer config show | grep convergence
    "mgr_osd_upgrade_check_convergence_factor": "0.800000",
</pre>

<pre>
2026-02-23T04:07:54.695+0000 7fa3a4b6b640 20 mgr.server _maximize_ok_to_upgrade_set found osd.24 to upgrade
2026-02-23T04:07:54.695+0000 7fa3a4b6b640 20 mgr.server _maximize_ok_to_upgrade_set found osd.20 to upgrade
2026-02-23T04:07:54.695+0000 7fa3a4b6b640 20 mgr.server _maximize_ok_to_upgrade_set found osd.21 to upgrade
2026-02-23T04:07:54.695+0000 7fa3a4b6b640 20 mgr.server _maximize_ok_to_upgrade_set found osd.22 to upgrade
2026-02-23T04:07:54.695+0000 7fa3a4b6b640 20 mgr.server _maximize_ok_to_upgrade_set found osd.29 to upgrade
2026-02-23T04:07:54.695+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23,26,27,28,18,25,24,20,21,22,29] -> 9 ok, 60 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23,26,27,28,18,25,24,20,21] -> 8 ok, 53 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23,26,27,28,18,25,24] -> 8 ok, 39 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23,26,27,28,18] -> 8 ok, 39 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23,26,27] -> 11 ok, 33 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23,26] -> 11 ok, 33 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19,23] -> 11 ok, 33 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29,19] -> 13 ok, 27 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24,29] -> 13 ok, 22 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25,24] -> 9 ok, 18 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28,25] -> 7 ok, 15 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27,28] -> 4 ok, 11 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26,27] -> 3 ok, 7 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 20 mgr.server _check_offlines_pgs [26] -> 2 ok, 2 not ok, 0 unknown
2026-02-23T04:07:54.696+0000 7fa3a4b6b640 -1 mgr.server reply reply (16) Device or resource busy unsafe to upgrade osd(s) at this time (2 PGs are or would become offline)
2026-02-23T04:07:54.781+0000 7fa3a4b6b640 10 mgr.server handle_report from 0x1e8e4800 osd.17
2026-02-23T04:07:54.781+0000 7fa3a4b6b640 20 mgr.server handle_report updating existing DaemonState for osd.17
2026-02-23T04:07:54.781+0000 7fa3a4b6b640 20 mgr update loading 0 new types, 0 old types, had 392 types, got 3294 bytes of data
2026-02-23T04:07:54.781+0000 7fa3a4b6b640 10 mgr.server handle_report daemon_health_metrics [SLOW_OPS(0|(0,0)),PENDING_CREATING_PGS(0|(0,0))]
2026-02-23T04:07:54.894+0000 7fa3809a3640  0 [rbd_support DEBUG root] PerfHandler: tick
2026-02-23T04:07:54.894+0000 7fa3809a3640 10 ceph_option_get mgr_stats_period found: 5
</pre>


18*0.8 = 14.4, the size of the second list should have be 14 since the selected convergence factor is 0.8

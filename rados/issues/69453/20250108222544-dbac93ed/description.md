/a/yuriw-2024-12-24_16:25:33-upgrade:quincy-x-squid-release-distro-default-smithi/8052051
<pre>
"2024-12-25T09:40:00.000158+0000 mon.a (mon.0) 336 : cluster [WRN] pg 7.4 is active+recovery_wait+undersized+degraded+remapped, acting [1,4]" in cluster log
2024-12-25T09:40:00.000148+0000 mon.a (mon.0) 335 : cluster [WRN] [WRN] PG_DEGRADED: Degraded data redundancy: 12290/201504 objects degraded (6.099%), 7 pgs degraded
2024-12-25T09:40:00.000158+0000 mon.a (mon.0) 336 : cluster [WRN]     pg 7.4 is active+recovery_wait+undersized+degraded+remapped, acting [1,4]
2024-12-25T09:40:00.000171+0000 mon.a (mon.0) 337 : cluster [WRN]     pg 7.5 is active+recovering+undersized+degraded+remapped, acting [7,2]
2024-12-25T09:40:00.000181+0000 mon.a (mon.0) 338 : cluster [WRN]     pg 7.6 is active+recovery_wait+undersized+degraded+remapped, acting [3,7]
2024-12-25T09:40:00.000191+0000 mon.a (mon.0) 339 : cluster [WRN]     pg 7.7 is active+recovery_wait+undersized+degraded+remapped, acting [6,3]
2024-12-25T09:40:00.000201+0000 mon.a (mon.0) 340 : cluster [WRN]     pg 7.d is active+recovery_wait+undersized+degraded+remapped, acting [6,1]
2024-12-25T09:40:00.000212+0000 mon.a (mon.0) 341 : cluster [WRN]     pg 7.e is active+recovery_wait+undersized+degraded+remapped, acting [2,5]
2024-12-25T09:40:00.000221+0000 mon.a (mon.0) 342 : cluster [WRN]     pg 7.f is active+recovery_wait+undersized+degraded+remapped, acting [3,7]
2024-12-25T09:40:00.000121+0000 mon.a (mon.0) 334 : cluster [WRN] Health detail: HEALTH_WARN Degraded data redundancy: 12290/201504 objects degraded (6.099%), 7 pgs de
...
2024-12-25T09:50:00.000119+0000 mon.a (mon.0) 833 : cluster [INF] overall HEALTH_OK
2024-12-25T09:50:00.000119+0000 mon.a (mon.0) 833 : cluster [INF] overall HEALTH_OK
</pre>

This warning was shown in the cluster log as part of a PG_DEGRADED warning. This is expected since we are restarting daemons to upgrade the cluster. The health eventually went back to OK.

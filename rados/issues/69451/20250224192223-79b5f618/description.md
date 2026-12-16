/a/yuriw-2024-12-24_16:11:09-rados-squid-release-distro-default-smithi/8051687
<pre>
4/1121892623,v1:172.21.15.129:6825/1121892623] conn(0x7fdef8038d80 msgr2=0x7fdef803b240 secure :-1 s=STATE_CONNECTION_ESTABLISHED l=1).mark_down
2024-12-25T12:09:02.725 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 --2- 172.21.15.3:0/119081707 >> [v2:172.21.15.129:6824/1121892623,v1:172.21.15.129:6825/1121892623] conn(0x7fdef8038d80 0x7fdef803b240 secure :-1 s=READY pgs=4674 cs=0 l=1 rev1=1 crypto rx=0x7fdf0c030000 tx=0x7fdf0c009000 comp rx=0 tx=0).stop
2024-12-25T12:09:02.725 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640 10 monclient: shutdown
2024-12-25T12:09:02.725 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640 20 monclient: shutdown discarding 0 pending message(s)
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 -- 172.21.15.3:0/119081707 >> [v2:172.21.15.3:3300/0,v1:172.21.15.3:6789/0] conn(0x7fdf1c0a1710 msgr2=0x7fdf1c12be10 secure :-1 s=STATE_CONNECTION_ESTABLISHED l=1).mark_down
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 --2- 172.21.15.3:0/119081707 >> [v2:172.21.15.3:3300/0,v1:172.21.15.3:6789/0] conn(0x7fdf1c0a1710 0x7fdf1c12be10 secure :-1 s=READY pgs=555 cs=0 l=1 rev1=1 crypto rx=0x7fdf0400b580 tx=0x7fdf0400ba40 comp rx=0 tx=0).stop
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf1ad76640  1 -- 172.21.15.3:0/119081707 reap_dead start
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 -- 172.21.15.3:0/119081707 shutdown_connections
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 --2- 172.21.15.3:0/119081707 >> [v2:172.21.15.3:3300/0,v1:172.21.15.3:6789/0] conn(0x7fdf1c0a1710 0x7fdf1c12be10 unknown :-1 s=CLOSED pgs=555 cs=0 l=1 rev1=1 crypto rx=0 tx=0 comp rx=0 tx=0).stop
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 -- 172.21.15.3:0/119081707 >> 172.21.15.3:0/119081707 conn(0x7fdf1c0a22c0 msgr2=0x7fdf1c138140 unknown :-1 s=STATE_NONE l=0).mark_down
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 -- 172.21.15.3:0/119081707 shutdown_connections
2024-12-25T12:09:02.726 INFO:teuthology.orchestra.run.smithi003.stderr:2024-12-25T12:09:02.704+0000 7fdf20eb7640  1 -- 172.21.15.3:0/119081707 wait complete.
2024-12-25T12:09:02.726 INFO:tasks.mon_thrash.mon_thrasher:final quorum is size 2
2024-12-25T12:09:02.726 INFO:tasks.mon_thrash.mon_thrasher:waiting for 90.0 secs before reviving monitors
2024-12-25T12:10:23.241 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
2024-12-25T12:10:23.241 DEBUG:teuthology.task.console_log:Killing console logger for smithi003
2024-12-25T12:10:23.242 DEBUG:teuthology.task.console_log:Killing console logger for smithi129
2024-12-25T12:10:23.242 DEBUG:teuthology.exit:Finished running handlers
</pre>

The job dies after we intentionally mark a mon down. The mon doesn't join quorum in time. I didn't see any evidence of something more wrong with the mon, so we might need to increase the time we wait for quorum. The test passed in a rerun.

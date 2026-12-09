/a/skanta-2026-10-28_03:26:26-rados-wip-bharath28-testing-20261027.075645-squid-distro-default-trial/685220

Description: rados/singleton/{all/osd-recovery mon_election/classic msgr-failures/none msgr/async-v1only objectstore/bluestore-hybrid rados supported-random-distro$/{ubuntu_latest}}

Test issue in rados/singleton/all/osd-recovery, found in squid, but test case is identical in main.

AI Summary: osd.1 took 29s to stop and blackhole_kill_osd() blocks until it exits, where the test expectation is it happens in under 20 (osd_heartbeat_grace : 20, osd_fast_fail_on_connection_refused: false), so osd.2 is not killed until after the mon has already marked osd.1 down, leaving osd.2 briefly the only up OSD for some PGs, which can then activate under min_size=1. The writes to that PG are stuck once osd.2 goes down, so IOs to those PGs hang consuming all 16 concurrent slots in the bench tool, which will never be freed as osd.2 is not brought back up until after the bench tool finishes, producting deadlock.

<pre>
2026-10-28T07:42:10.994 DEBUG:tasks.ceph.osd.1:waiting for process to exit
...
2026-10-28T07:42:40.032 INFO:tasks.ceph.osd.1:Stopped
2026-10-28T07:42:40.036 DEBUG:tasks.ceph.osd.2:waiting for process to exit
</pre>

<pre>
2026-10-28T07:43:28.196 INFO:tasks.osd_recovery:rados -p rbd bench 15 write -b 4096
2026-10-28T07:43:28.202 DEBUG:teuthology.orchestra.run.trial171:> adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage rados -p rbd bench 15 write -b 4096
2026-10-28T07:43:28.228 INFO:teuthology.orchestra.run.trial171.stdout:hints = 1
2026-10-28T07:43:28.231 INFO:teuthology.orchestra.run.trial171.stdout:Maintaining 16 concurrent writes of 4096 bytes to objects of size 4096 for up to 15 seconds or 0 objects
2026-10-28T07:43:28.234 INFO:teuthology.orchestra.run.trial171.stdout:Object prefix: benchmark_data_trial171_16168
2026-10-28T07:43:28.237 INFO:teuthology.orchestra.run.trial171.stdout:  sec Cur ops   started  finished  avg MB/s  cur MB/s last lat(s)  avg lat(s)
2026-10-28T07:43:28.239 INFO:teuthology.orchestra.run.trial171.stdout:    0       0         0         0         0         0           -           0
2026-10-28T07:43:29.228 INFO:teuthology.orchestra.run.trial171.stdout:    1      16        60        44  0.171863  0.171875  0.00219096  0.00466749
2026-10-28T07:43:30.228 INFO:teuthology.orchestra.run.trial171.stdout:    2      16        60        44 0.0859318         0           -  0.00466749
2026-10-28T07:43:31.228 INFO:teuthology.orchestra.run.trial171.stdout:    3      16        60        44 0.0572879         0           -  0.00466749
2026-10-28T07:43:32.228 INFO:teuthology.orchestra.run.trial171.stdout:    4      16        60        44 0.0429664         0           -  0.00466749
2026-10-28T07:43:33.228 INFO:teuthology.orchestra.run.trial171.stdout:    5      16        60        44 0.0343733         0           -  0.00466749
...
2026-10-28T13:38:00.430 INFO:teuthology.orchestra.run.trial171.stdout:21271      16        60        44 8.07979e-06         0           -  0.00466749
2026-10-28T13:38:01.430 INFO:teuthology.orchestra.run.trial171.stdout:21272      16        60        44 8.07941e-06         0           -  0.00466749
2026-10-28T13:38:02.430 INFO:teuthology.orchestra.run.trial171.stdout:21273      16        60        44 8.07903e-06         0           -  0.00466749
2026-10-28T13:38:03.430 INFO:teuthology.orchestra.run.trial171.stdout:21274      16        60        44 8.07865e-06         0           -  0.00466749
2026-10-28T13:38:04.430 INFO:teuthology.orchestra.run.trial171.stdout:21275      16        60        44 8.07827e-06         0           -  0.00466749
2026-10-28T13:38:04.900 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
2026-10-28T13:38:04.906 DEBUG:teuthology.task.console_log:Killing console logger for trial171
2026-10-28T13:38:04.910 DEBUG:teuthology.exit:Finished running handlers
</pre>

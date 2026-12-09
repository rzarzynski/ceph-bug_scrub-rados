/a/yuriw-2026-08-08_14:04:25-rados-wip-yuri3-testing-20260808.022747-main-distro-default-trial/446684
<pre>
2026-08-09T12:34:52.833 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:52.824+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:52.833 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:52.832+0000 75d2e77fe6c0  1 -- 10.20.193.15:0/1465588215 >> v1:10.20.193.155:6789/0 conn(0x75d2cc043ef0 legacy=0x75d2cc067370 unknown :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_bulk peer close file descriptor 12
2026-08-09T12:34:52.834 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:52.832+0000 75d2e77fe6c0  1 -- 10.20.193.15:0/1465588215 >> v1:10.20.193.155:6789/0 conn(0x75d2cc043ef0 legacy=0x75d2cc067370 unknown :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_until read failed
2026-08-09T12:34:52.834 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:52.832+0000 75d2e77fe6c0  1 --1- 10.20.193.15:0/1465588215 >> v1:10.20.193.155:6789/0 conn(0x75d2cc043ef0 0x75d2cc067370 :-1 s=OPENED pgs=568 gs=277 cs=1 l=1).handle_message read tag failed
2026-08-09T12:34:52.834 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:52.832+0000 75d2e77fe6c0  1 --1- 10.20.193.15:0/1465588215 >> v1:10.20.193.155:6789/0 conn(0x75d2cc043ef0 0x75d2cc067370 :-1 s=OPENED pgs=568 gs=277 cs=1 l=1).fault on lossy channel, failing
2026-08-09T12:34:52.834 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:52.832+0000 75d2e5ffb6c0 10 monclient(hunting): ms_handle_reset hunted mon v1:10.20.193.155:6789/0
2026-08-09T12:34:53.279 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:53.278+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:53.280 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:53.278+0000 75d2e67fc6c0  1 -- 10.20.193.15:0/1465588215 >> v1:10.20.193.15:6790/0 conn(0x75d2cc067a80 legacy=0x75d2cc0437e0 unknown :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_bulk peer close file descriptor 10
2026-08-09T12:34:53.280 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:53.278+0000 75d2e67fc6c0  1 -- 10.20.193.15:0/1465588215 >> v1:10.20.193.15:6790/0 conn(0x75d2cc067a80 legacy=0x75d2cc0437e0 unknown :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_until read failed
2026-08-09T12:34:53.280 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:53.278+0000 75d2e67fc6c0  1 --1- 10.20.193.15:0/1465588215 >> v1:10.20.193.15:6790/0 conn(0x75d2cc067a80 0x75d2cc0437e0 :-1 s=OPENED pgs=571 gs=276 cs=1 l=1).handle_message read tag failed
2026-08-09T12:34:53.280 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:53.278+0000 75d2e67fc6c0  1 --1- 10.20.193.15:0/1465588215 >> v1:10.20.193.15:6790/0 conn(0x75d2cc067a80 0x75d2cc0437e0 :-1 s=OPENED pgs=571 gs=276 cs=1 l=1).fault on lossy channel, failing
2026-08-09T12:34:53.280 INFO:teuthology.orchestra.run.trial015.stderr:2026-08-09T12:34:53.278+0000 75d2e5ffb6c0 10 monclient(hunting): ms_handle_reset hunted mon v1:10.20.193.15:6790/0
2026-08-09T12:34:53.499 DEBUG:teuthology.orchestra.run:got remote process result: 124
2026-08-09T12:34:53.499 ERROR:tasks.mon_thrash.mon_thrasher:exception:
Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/mon_thrash.py", line 281, in do_thrash
    self._do_thrash()
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/mon_thrash.py", line 376, in _do_thrash
    self.manager.wait_for_mon_quorum_size(len(mons)-len(mons_to_kill))
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/ceph_manager.py", line 3372, in wait_for_mon_quorum_size
    if len(self.get_mon_quorum()) == size:
           ^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/ceph_manager.py", line 3349, in get_mon_quorum
    out = self.raw_cluster_cmd('quorum_status')
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/ceph_manager.py", line 1713, in raw_cluster_cmd
    return self.run_cluster_cmd(**kwargs).stdout.getvalue()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/ceph_manager.py", line 1704, in run_cluster_cmd
    return self.controller.run(**kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_1fcba62fdc66bf66c0e46aa34af7211788698d08/teuthology/orchestra/remote.py", line 596, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_1fcba62fdc66bf66c0e46aa34af7211788698d08/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_1fcba62fdc66bf66c0e46aa34af7211788698d08/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_1fcba62fdc66bf66c0e46aa34af7211788698d08/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed on trial015 with status 124: 'sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph quorum_status'
2026-08-09T12:34:53.506 INFO:tasks.daemonwatchdog.daemon_watchdog:MonitorThrasher failed
</pre>


It appears that the slow ops started when the thrasher killed mon.a. The thrasher was waiting for mon.b and mon.c to form a quorum of 2 before going and reviving mon.a, but quorum 2 was never reached.
<pre>
$ cat teuthology.log | grep "tasks\.mon_thrash\|slow op"
2026-08-09T12:23:41.776 INFO:tasks.mon_thrash:Beginning mon_thrash...
...
2026-08-09T12:23:42.311 INFO:tasks.mon_thrash.ceph_manager:waiting for clean
2026-08-09T12:23:42.665 INFO:tasks.mon_thrash.ceph_manager:clean!
2026-08-09T12:23:42.847 DEBUG:tasks.mon_thrash:Yielding
2026-08-09T12:23:42.885 INFO:tasks.mon_thrash.mon_thrasher:start thrashing
2026-08-09T12:23:42.886 INFO:tasks.mon_thrash.mon_thrasher:seed: 1786278222, revive delay: 90.0, thrash delay: 1.0 thrash many: False, maintain quorum: True store thrash: False, probability: 50 freeze mon: prob 10.0 duration 15.0
2026-08-09T12:23:42.886 INFO:tasks.mon_thrash.ceph_manager:waiting for quorum size 3
2026-08-09T12:23:43.101 INFO:tasks.mon_thrash.ceph_manager:quorum is size 3
2026-08-09T12:23:43.101 INFO:tasks.mon_thrash.mon_thrasher:making sure all monitors are in the quorum
2026-08-09T12:23:43.102 INFO:tasks.mon_thrash.mon_thrasher:waiting for quorum size 3 for mon a
2026-08-09T12:23:43.253 INFO:tasks.mon_thrash.mon_thrasher:final quorum is size 3
2026-08-09T12:23:43.253 INFO:tasks.mon_thrash.mon_thrasher:waiting for quorum size 3 for mon c
2026-08-09T12:23:43.364 INFO:tasks.mon_thrash.mon_thrasher:final quorum is size 3
2026-08-09T12:23:43.364 INFO:tasks.mon_thrash.mon_thrasher:waiting for quorum size 3 for mon b
...
2026-08-09T12:32:46.177 INFO:tasks.mon_thrash.mon_thrasher:monitors to thrash: ['a']
2026-08-09T12:32:46.178 INFO:tasks.mon_thrash.mon_thrasher:monitors to freeze: []
2026-08-09T12:32:46.178 INFO:tasks.mon_thrash.mon_thrasher:thrashing mon.a
2026-08-09T12:32:46.178 INFO:tasks.mon_thrash.mon_thrasher:killing mon.a
2026-08-09T12:32:46.189 INFO:tasks.mon_thrash.ceph_manager:waiting for quorum size 2
2026-08-09T12:33:17.830 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:17.820+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 3 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:22.830 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:22.820+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 6 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:23.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:23.275+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 1 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:27.830 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:27.821+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 15 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:28.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:28.275+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 4 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:32.830 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:32.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 25 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:33.277 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:33.275+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 9 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:37.830 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:37.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:38.277 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:38.276+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:42.831 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:42.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:43.279 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:43.275+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:47.831 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:47.823+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:48.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:48.275+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:52.831 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:52.823+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:53.277 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:53.275+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:33:57.831 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:33:57.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:33:58.277 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:33:58.276+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:02.831 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:02.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:03.279 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:03.276+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:07.832 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:07.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:08.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:08.276+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:12.833 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:12.822+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:13.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:13.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:17.832 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:17.823+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:18.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:18.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:22.832 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:22.823+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:23.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:23.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:27.832 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:27.823+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:28.278 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:28.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:32.833 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:32.823+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:33.281 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:33.276+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:37.834 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:37.824+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:38.279 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:38.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:42.833 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:42.824+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:43.280 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:43.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:47.833 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:47.824+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:48.279 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:48.277+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:52.833 INFO:tasks.ceph.mon.b.trial155.stderr:2026-08-09T12:34:52.824+0000 7f0e386d36c0 -1 mon.b@1(electing) e1 get_health_metrics reporting 31 slow ops, oldest is log(1 entries from seq 17 at 2026-08-09T12:32:46.159930+0000)
2026-08-09T12:34:53.279 INFO:tasks.ceph.mon.c.trial015.stderr:2026-08-09T12:34:53.278+0000 7204b9a176c0 -1 mon.c@2(electing) e1 get_health_metrics reporting 14 slow ops, oldest is log(1 entries from seq 7 at 2026-08-09T12:32:50.471042+0000)
2026-08-09T12:34:53.499 ERROR:tasks.mon_thrash.mon_thrasher:exception:
2026-08-09T12:34:54.445 INFO:tasks.mon_thrash:joining mon_thrasher
2026-08-09T12:34:54.445 INFO:tasks.mon_thrash.ceph_manager:waiting for quorum size 3
</pre>

The reproducibility of this error is rare, as multiple reruns of this test afterwards passed.

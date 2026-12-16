/a/skanta-2026-11-26_06:23:16-rados-wip-bharath37-testing-20261125.115806-main-distro-default-trial/795528

*Description:*
rados/thrash-erasure-code-stretch/{ceph clusters/{fixed-4} erasure-code/{ec_optimizations/on/{num_zones/2/{2 profile/jerasure-k=2-m=1} on} fast/fast} mon_election/classic msgr-failures/fastclose objectstore/{bluestore/{alloc$/{btree} base mem$/{normal-2} onode-segment$/{512K} write$/{v1/{compr$/{no$/{no}} v1}}}} rados recovery-overrides/{more-partial-recovery} supported-random-distro/{ubuntu_26.04} thrashers/zone-default thrashosds-health workloads/rados-default}

*Failure*:

The job's failure_reason is a timeout on ceph status:

<pre>
Command failed on trial034 with status 124: 'sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph status --format=json'
</pre>

But the real failure is two OSDs failing to restart (below).
Primary failure: two OSDs fail fsck on mount after a clean stop

The stretch_zone_thrash thrasher killed zone1 (OSDs 0-7 + mon.a) at 11:06:55, held it down 60s, and revived it at 11:08:16. The OSDs were stopped cleanly (SIGTERM via the daemon helper; bdev-inject-crash fired zero times in the entire run). On revive, osd.4 (trial034) and osd.7 (trial113), both in zone1, failed bluestore fsck on mount and did not start.

*osd.4 (remote/trial034/log/ceph-osd.4.log.gz):*

<pre>
2026-11-26T11:08:18.561+0000 -1 bluestore(/var/lib/ceph/osd/ceph-4) fsck error: found stray (per-pg) omap data on omap_head  key 0x0000000000000003F1F8475000000000000015DA2D5594 0 0
2026-11-26T11:08:18.561+0000  2 bluestore(/var/lib/ceph/osd/ceph-4) _fsck_on_open pool -1 -> (1492 objects, 0 shared blobs, 6684 omaps, 303043 bytes in omap keys, 12705679 bytes in omap vals, 8008664 bytes stored, 12054528 bytes allocated)
2026-11-26T11:08:18.561+0000  1 bluestore(/var/lib/ceph/osd/ceph-4) _fsck_on_open <<<FINISH>>> with 1 errors, 0 warnings, 0 repaired, 1 remaining in 0.071162 seconds
2026-11-26T11:08:18.604+0000 -1 bluestore(/var/lib/ceph/osd/ceph-4) _mount fsck found 1 errors
2026-11-26T11:08:18.604+0000 -1 osd.4 0 OSD:init: unable to mount object store
2026-11-26T11:08:18.604+0000 -1  ** ERROR: osd init failed: (5) Input/output error
</pre>

*osd.7 (remote/trial113/log/ceph-osd.7.log.gz):*

<pre>
2026-11-26T11:08:17.994+0000 -1 bluestore(/var/lib/ceph/osd/ceph-7) fsck error: found stray (per-pg) omap data on omap_head  key 0x0000000000000003F1F84750000000000000154E2D5454 0 0
2026-11-26T11:08:17.995+0000  1 bluestore(/var/lib/ceph/osd/ceph-7) _fsck_on_open <<<FINISH>>> with 1 errors, 0 warnings, 0 repaired, 1 remaining in 0.077670 seconds
2026-11-26T11:08:18.036+0000 -1 bluestore(/var/lib/ceph/osd/ceph-7) _mount fsck found 1 errors
2026-11-26T11:08:18.036+0000 -1 osd.7 0 OSD:init: unable to mount object store
2026-11-26T11:08:18.036+0000 -1  ** ERROR: osd init failed: (5) Input/output error
</pre>

Both report a single _fsck error: found stray (per-pg) omap data on omap_head_ , with near-identical keys (...03F1F8475..., differing in the trailing object portion).
No other OSD in the run reports an fsck error. There is no crash/assert/coredump; the OSDs exit cleanly with EIO because bluestore fsck on mount is enabled in this suite.

*How the above led to the status 124*

osd.4 and osd.7 never come back after the 11:08:16 revive.
The daemon watchdog counts them down until the daemon-down timeout is exceeded and barks:

<pre>
2026-11-26T11:13:24.552 INFO:tasks.daemonwatchdog.daemon_watchdog:BARK! unmounting mounts and killing all daemons
</pre>

All mons are killed:

<pre>
2026-11-26T11:13:26.461+0000 -1 mon.a@0(peon) e19 *** Got Signal Terminated ***
2026-11-26T11:13:26.467+0000 -1 mon.c@2(leader) e19 *** Got Signal Terminated ***
2026-11-26T11:13:26.467+0000 -1 mon.b@1(peon) e19 *** Got Signal Terminated ***
</pre>

The ceph-task teardown's wait_for_clean() had been polling ceph status successfully every ~3.5s. The poll issued one second after the mons died has no quorum to answer it and hits the timeout 120 wrapper:

<pre>
2026-11-26T11:13:27.272 DEBUG:teuthology.orchestra.run.trial034:> sudo adjust-ulimits ceph-coverage .../coverage timeout 120 ceph --cluster ceph status --format=json
2026-11-26T11:15:27.289 DEBUG:teuthology.orchestra.run:got remote process result: 124
</pre>

*Teuthology Traceback:*

<pre>
2026-11-26T11:13:27.272 DEBUG:teuthology.orchestra.run.trial034:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph status --format=json
2026-11-26T11:15:27.289 DEBUG:teuthology.orchestra.run:got remote process result: 124
2026-11-26T11:15:27.297 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/contextutil.py", line 32, in nested
    yield vars
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_c2b9f2f19ea1ad17755a26cc5608a956a6431e55/qa/tasks/ceph.py", line 2501, in task
    ctx.managers[cluster_name].wait_for_clean()
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_c2b9f2f19ea1ad17755a26cc5608a956a6431e55/qa/tasks/ceph_manager.py", line 3106, in wait_for_clean
    if self.get_is_making_recovery_progress():
       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_c2b9f2f19ea1ad17755a26cc5608a956a6431e55/qa/tasks/ceph_manager.py", line 2887, in get_is_making_recovery_progress
    status = self.raw_cluster_status()
             ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_c2b9f2f19ea1ad17755a26cc5608a956a6431e55/qa/tasks/ceph_manager.py", line 2205, in raw_cluster_status
    status = self.raw_cluster_cmd('status', '--format=json')
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_c2b9f2f19ea1ad17755a26cc5608a956a6431e55/qa/tasks/ceph_manager.py", line 1782, in raw_cluster_cmd
    return self.run_cluster_cmd(**kwargs).stdout.getvalue()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_c2b9f2f19ea1ad17755a26cc5608a956a6431e55/qa/tasks/ceph_manager.py", line 1773, in run_cluster_cmd
    return self.controller.run(**kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/remote.py", line 599, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed on trial034 with status 124: 'sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph status --format=json'
</pre>

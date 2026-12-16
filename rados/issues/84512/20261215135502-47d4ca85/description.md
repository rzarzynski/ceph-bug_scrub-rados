_Analyzed by the qa_triage tool, with an AI analysis that a person checked before filing it._

Seen in 1 job of skanta-2026-12-02_04:35:20-rados-wip-bharath8-testing-20261201.060339-umbrella-distro-default-trial:
* https://pulpito.ceph.com/skanta-2026-12-02_04:35:20-rados-wip-bharath8-testing-20261201.060339-umbrella-distro-default-trial/813428/

Failure: hit max job timeout

What the analysis found:

The job ran a radosbench workload against a squid-client cluster while the OSD thrasher killed and revived OSDs. Around 05:40 the monitors stopped answering: ceph CLI calls timed out connecting to the cluster. When the thrasher revived osd.10, it could not authenticate with any monitor and never created its admin socket, so the thrasher failed. Teardown then hung on a dump_ops_in_flight call to osd.10 until the max job timeout. The logs here do not show why the monitors went away (a watchdog bark, a mon crash, or something else), so no candidate can be confirmed. It is not 83839: osd.10's start failed on the mon authentication timeout, not on a systemd spawn error.

How to check it:
1. Where the job died. Open teuthology.log at line 1314284 (the kill), then line 1293687 (the last command). The job was killed at the max job timeout at 11:09:36. The last command, started at 06:01:41, was the thrasher's dump_ops_in_flight against osd.10 through cephadm shell. That command never returned. The hang is a symptom.
   teuthology.log:1314284: 2026-12-02T11:09:36.652 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
   teuthology.log:1293687: 2026-12-02T06:01:41.579 DEBUG:teuthology.orchestra.run.trial190:> sudo /home/ubuntu/cephtest/cephadm --image quay.ceph.io/ceph-ci/ceph:0efe9c9ce748ed09e38433b6b1ec5b1ee0fa38ee shell --fsid 25d7bef1-ee0f-11f1-8dae-d404e6e7d460 -- ceph daemon osd.10 dump_ops_in_flight
2. Thrasher failed reviving osd.10. Search teuthology.log for 'timed out waiting for admin_socket' (around line 1293705) and 'authenticate timed out after 300' (line 1293467). osd.10 was restarted but exited because it could not get its config from any monitor ('failed to fetch mon config'). Its systemd unit failed with 'exit-code'. The thrasher then gave up waiting for the admin socket. The radosbench run.wait also timed out later. The explanation.txt tree stopped at 'unknown' here.
   teuthology.log:1293467: 2026-12-02T06:00:21.347 INFO:journalctl@ceph.osd.10.trial190.stdout:Dec 02 06:00:21 trial190 ceph-osd[337544]: monclient(hunting): authenticate timed out after 300
   teuthology.log:1293705: Exception: timed out waiting for admin_socket to appear after osd.10 restart
   teuthology.log:1293479: 2026-12-02T06:00:21.796 INFO:journalctl@ceph.osd.10.trial190.stdout:Dec 02 06:00:21 trial190 systemd[1]: ceph-25d7bef1-ee0f-11f1-8dae-d404e6e7d460@osd.10.service: Failed with result 'exit-code'.
3. The monitors went away around 05:40. Search teuthology.log for 'RADOS timed out' (line 1292123) and look at lines 1269069 to 1292122. The last mon health message is PG_AVAILABILITY at 05:39:44. At 05:40:14, signals to the osd.5 container fail because it is already stopped and then gone. From 05:45 on, ceph CLI calls cannot connect to the cluster. Something stopped or killed the monitors between 05:40 and 05:45, possibly a daemon watchdog bark or a mon crash, but the error-looking excerpts here show neither.
   teuthology.log:1269069: 2026-12-02T05:39:44.442 INFO:journalctl@ceph.mon.a.trial003.stdout:Dec 02 05:39:44 trial003 ceph-mon[24976]: Health check failed: Reduced data availability: 7 pgs inactive (PG_AVAILABILITY)
   teuthology.log:1291524: 2026-12-02T05:40:14.103 INFO:teuthology.orchestra.run.trial087.stderr:Error: can only kill running containers. 3077b12a69ac04a9d7026cf388e9577d30aa25d9a30a121cbb222c954ecd2a4f is in state stopped: container state improper
   teuthology.log:1292123: 2026-12-02T05:45:14.394 INFO:teuthology.orchestra.run.trial003.stderr:[errno 110] RADOS timed out (error connecting to the cluster)
4. Why no candidate fits. Compare with candidates.yaml records 83839, 80145 and 79024. 83839 needs 'Failed to spawn executor: Device or resource busy', which is not here. 80145 needs an OSD the thrasher did not kill marked down while still running. 79024 needs osd-dispatch-delay, but this job uses osd-delay. None of them explains the monitors disappearing. PR #74008 (OSDMap.cc) and PR #74475 (CrushWrapper.cc) are under test and could crash a monitor, but nothing here shows that.
5. What to check next. In teuthology.log, search for 'BARK', 'daemon_watchdog' and 'mon.' failures between 05:36 and 05:45. Open remote/*/log/ceph-mon.*.log.gz and look for 'Caught signal' or 'FAILED ceph_assert'. Check remote/*/log/ceph-osd.5.log.gz for a crash. A mon crash with an OSDMap or CrushWrapper frame would point to PR #74008 or #74475. A watchdog bark that names a failed daemon would give the real first failure. Triage from that daemon.

What qa_triage's checks found:

<pre>
1. What went wrong first? hung: the job did not finish, and was killed at 11:09:36: hit max job timeout
   teuthology.log:1314284: 2026-12-02T11:09:36.652 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
2. What was the job doing when it was killed? command: the full_sequential task was the last one teuthology started before the job was killed; a task started before it that runs in the background (a workload or a thrasher), which teuthology waits for as it unwinds, may be what hung. The last command the job ran was "cephadm --image quay.ceph.io/ceph-ci/ceph:0efe9c9ce748ed09e38433b6b1ec5b1ee0fa38ee shell --fsid 25d7bef1-ee0f-11f1-8dae-d404e6e7d460 -- ceph"
   teuthology.log:1293687: 2026-12-02T06:01:41.579 DEBUG:teuthology.orchestra.run.trial190:> sudo /home/ubuntu/cephtest/cephadm --image quay.ceph.io/ceph-ci/ceph:0efe9c9ce748ed09e38433b6b1ec5b1ee0fa38ee shell --fsid 25d7bef1-ee0f-11f1-8dae-d404e6e7d460 -- ceph daemon osd.10 dump_ops_in_flight
   teuthology.log:1314284: 2026-12-02T11:09:36.652 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
3. Why did the command hang? unknown: none of the failures this node knows
Inconclusive: hung/command.
Facts: task=full_sequential; hung_task=full_sequential; command=cephadm --image quay.ceph.io/ceph-ci/ceph:0efe9c9ce748ed09e38433b6b1ec5b1ee0fa38ee shell --fsid 25d7bef1-ee0f-11f1-8dae-d404e6e7d460 -- ceph
Question for a judge: Why did the full_sequential task hang?
</pre>

The lines that show it:

<pre>
teuthology.log:1314284: 2026-12-02T11:09:36.652 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
teuthology.log:1293687: 2026-12-02T06:01:41.579 DEBUG:teuthology.orchestra.run.trial190:> sudo /home/ubuntu/cephtest/cephadm --image quay.ceph.io/ceph-ci/ceph:0efe9c9ce748ed09e38433b6b1ec5b1ee0fa38ee shell --fsid 25d7bef1-ee0f-11f1-8dae-d404e6e7d460 -- ceph daemon osd.10 dump_ops_in_flight
teuthology.log:1314284: 2026-12-02T11:09:36.652 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
</pre>

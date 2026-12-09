/a/lflores-2026-10-13_21:35:20-rados-wip-lflores-testing-5-2026-10-12-1143-distro-default-gibba
3 Jobs: ['634603', '634596', '634575']

*Description:*

rados/upgrade/cephx/release-X/{… 00-from/v20.2.0 … 02-workload/radosbench … 13-healthy} failed on gibba hosts.
The failure comes from the workload and roles layout exhausting the root filesystem on gibba022. It is not a cephx or
upgrade-logic problem. The final reported error is a ceph osd dump timeout, which is a late symptom.

*Sequence leading to failure:(Job: 634603)*

<pre>
22:53:52: the 900 s radosbench workload (time: 900, 02-workload/radosbench) starts at about 123 MB/s. install.upgrade starts in the same window.
23:03:14: osd.4 aborts with bdev(… /var/lib/ceph/osd/ceph-4/block) _aio_thread got r=-28 (No space left on device).
23:04:32: mon.a fails with rocksdb: submit_common error: IO error: No space left on device … store.db/000016.log, then ceph_abort_msg("failed to write to db").
23:08:17: the teuthology daemon watchdog sees osd.4 failed for about 301 s and logs BARK! unmounting mounts and killing all daemons.
23:08:19: SIGTERM goes to all remaining daemons, including mon.b and mon.c, which were still in quorum.
23:35:16: install.upgrade finishes. The ceph.restart task restarts only the mgrs, and every mon is down, so all client connections fail.
23:39:16: ceph osd dump hits its 120 s timeout, which produces the traceback.
</pre>

*Root cause:*

release-X/roles.yaml places 5 OSDs on each OSD host (osd.0-4 and osd.5-9, from commit 772a62c1afa "qa: add more OSDs").
gibba nodes expose only 4 scratch LVs (/dev/vg_nvme/lv_1…lv_4). osd.0-3 and osd.5-8 get a device. osd.4 and osd.9 do not, and 
keep their data on the root filesystem. mkfs sizes each bluestore block file at 100 GiB sparse (_setup_block_symlink_or_file 
resized block file to 100 GiB). The file for osd.4 lives on root and grows under the write load. The mon store is on the same
root fs. The background radosbench writes about 123 MB/s, roughly 69 GB logical before the crash, and replication multiplies
that across the OSDs.

*Comparison with a passing run on the same machine type:*

Another upgrade job from the same run passed:
The passing job did not write data and is a key differentiator here.
(See job: /a/lflores-2026-10-12_22:55:44-rados-wip-lflores-testing-5-2026-10-12-1143-distro-default-gibba/630436)

The job that failed had 02-workload/radosbench for 900 secs and wrote about 69 GB logical in 560 secs, before the crash.
The job that passed had 02-workload/none only wrote about 4.4 GB (only the final 10 s radosbench)

Any 02-workload/radosbench variant that lands on a machine with 4 scratch devices and a root fs of this size can
fail this way regardless of the code under test. This hides real upgrade regressions behind an infrastructure failure.

*Possible remediation steps:*

1. Check how other 02-workload/radosbench jobs of this suite fared on gibba and on other machine types.
2. Make the suite's roles match the available devices, with at most 4 OSDs per host on gibba (instead of 5), or 
3. Cap the workload with bluestore block size and/or a shorter radosbench time.
4. Alternatively, increase root-fs capacity on gibba nodes.

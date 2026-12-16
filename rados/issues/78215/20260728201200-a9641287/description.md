QA run: https://tracker.ceph.com/issues/78089
Job is: /a/skanta-2026-07-12_15:01:05-rados-wip-bharath4-testing-2026-07-09-1342-distro-default-trial/358474

Running rados/load-gen-mostlyread.sh. I think the test is finishing:

<pre>
2026-07-12T15:33:10.140 INFO:tasks.workunit.client.1.trial078.stdout:waiting for all operations to complete
2026-07-12T15:33:10.141 INFO:tasks.workunit.client.1.trial078.stdout:cleaning up objects
</pre>

More socket failures being injected in the meantime:

<pre>
2026-07-12T15:33:52.583 INFO:tasks.workunit.client.1.trial078.stderr:2026-07-12T15:33:52.571+0000 7b734f3dc6c0  0 -- 10.20.193.78:0/3270810148 >> v2:10.20.193.24:6813/3537475920 conn(0x7b73301013a0 msgr2=0x7b73300bdc80 crc :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_until injecting socket failure
2026-07-12T15:33:52.764 INFO:tasks.workunit.client.1.trial078.stderr:2026-07-12T15:33:52.751+0000 7b734f3dc6c0  0 -- 10.20.193.78:0/3270810148 >> v2:10.20.193.24:6813/3537475920 conn(0x7b7330111320 msgr2=0x7b7330100030 crc :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_until injecting socket failure
2026-07-12T15:33:52.802 INFO:tasks.workunit.client.0.trial024.stderr:2026-07-12T15:33:52.807+0000 7672216376c0  0 -- 10.20.193.24:0/16069295 >> v2:10.20.193.78:6804/1338171369 conn(0x7672000cf700 msgr2=0x7672000d1dd0 crc :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_until injecting socket failure
2026-07-12T15:33:55.806 INFO:tasks.workunit.client.1.trial078.stderr:2026-07-12T15:33:55.794+0000 7b734f3dc6c0  0 -- 10.20.193.78:0/3270810148 >> v2:10.20.193.78:6804/1338171369 conn(0x7b7330108120 msgr2=0x7b73301525f0 crc :-1 s=STATE_CONNECTION_ESTABLISHED l=1).read_until injecting socket failure
2026-07-12T15:33:56.233 INFO:tasks.ceph.mgr.y.trial024.stderr:DEBUG:mgr_util:scanning for idle connections...
2026-07-12T15:33:56.233 INFO:tasks.ceph.mgr.y.trial024.stderr:DEBUG:mgr_util:No idle connections to clean up.
2026-07-12T15:33:56.245 INFO:tasks.ceph.mgr.y.trial024.stderr:DEBUG:mgr_util:scanning for idle connections...
2026-07-12T15:33:56.246 INFO:tasks.ceph.mgr.y.trial024.stderr:DEBUG:mgr_util:No idle connections to clean up.
2026-07-12T15:33:56.246 INFO:tasks.ceph.mgr.y.trial024.stderr:DEBUG:mgr_util:scanning for idle connections...
2026-07-12T15:33:56.246 INFO:tasks.ceph.mgr.y.trial024.stderr:DEBUG:mgr_util:No idle connections to clean up.
</pre>

Remove the mount points, then a pg dump comes in after and fails with ceph-coverage error:

<pre>
2026-07-12T15:34:52.265 DEBUG:teuthology.orchestra.run.trial078:> sudo rm -rf -- /home/ubuntu/cephtest/mnt.1/client.1/tmp
2026-07-12T15:34:52.314 INFO:tasks.workunit:Stopping ['rados/load-gen-mostlyread.sh'] on client.1...
2026-07-12T15:34:52.314 DEBUG:teuthology.orchestra.run.trial078:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.1 /home/ubuntu/cephtest/clone.client.1
2026-07-12T15:34:52.683 DEBUG:teuthology.parallel:result is None
2026-07-12T15:34:52.683 DEBUG:teuthology.orchestra.run.trial024:> sudo rm -rf -- /home/ubuntu/cephtest/mnt.0/client.0
2026-07-12T15:34:52.695 INFO:tasks.workunit:Deleted dir /home/ubuntu/cephtest/mnt.0/client.0
2026-07-12T15:34:52.696 DEBUG:teuthology.orchestra.run.trial024:> rmdir -- /home/ubuntu/cephtest/mnt.0
2026-07-12T15:34:52.741 INFO:tasks.workunit:Deleted artificial mount point /home/ubuntu/cephtest/mnt.0/client.0
2026-07-12T15:34:52.741 DEBUG:teuthology.orchestra.run.trial078:> sudo rm -rf -- /home/ubuntu/cephtest/mnt.1/client.1
2026-07-12T15:34:52.750 INFO:tasks.workunit:Deleted dir /home/ubuntu/cephtest/mnt.1/client.1
2026-07-12T15:34:52.751 DEBUG:teuthology.orchestra.run.trial078:> rmdir -- /home/ubuntu/cephtest/mnt.1
2026-07-12T15:34:52.795 INFO:tasks.workunit:Deleted artificial mount point /home/ubuntu/cephtest/mnt.1/client.1
2026-07-12T15:34:52.795 DEBUG:teuthology.run_tasks:Unwinding manager ceph
2026-07-12T15:34:52.809 INFO:tasks.ceph.ceph_manager.ceph:waiting for clean
2026-07-12T15:34:52.810 DEBUG:teuthology.orchestra.run.trial024:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph pg dump --format=json
2026-07-12T15:34:52.818 INFO:teuthology.orchestra.run.trial024.stderr:/usr/bin/adjust-ulimits: 16: exec: ceph-coverage: not found
2026-07-12T15:34:52.819 DEBUG:teuthology.orchestra.run:got remote process result: 127
</pre>

/a/yuriw-2022-06-23_16:06:40-rados-wip-yuri7-testing-2022-06-23-0725-octopus-distro-default-smithi/6894952
<pre><code class="text">
2022-06-23T18:13:58.559 INFO:tasks.mon_thrash.mon_thrasher:waiting for 20.0 secs before reviving monitors
2022-06-23T18:13:59.012 INFO:tasks.workunit.client.0.smithi162.stderr:weight-set for pool 'cool' already created
2022-06-23T18:13:59.021 INFO:tasks.workunit.client.0.smithi162.stderr:+ ceph osd crush weight-set create cold positional
2022-06-23T18:14:00.029 INFO:tasks.workunit.client.0.smithi162.stderr:weight-set for pool 'cold' already created
2022-06-23T18:14:00.036 INFO:tasks.workunit.client.0.smithi162.stderr:+ ceph osd crush rm-device-class osd.0
2022-06-23T18:14:02.317 INFO:tasks.workunit.client.0.smithi162.stderr:osd.0 belongs to no class, done removing class of osd(s):
2022-06-23T18:14:02.329 INFO:tasks.workunit.client.0.smithi162.stderr:+ ceph osd crush weight-set reweight-compat osd.0 10.5
2022-06-23T18:14:02.630 INFO:tasks.workunit.client.0.smithi162.stderr:Error ENOENT: no backward-compatible weight-set
2022-06-23T18:14:02.634 DEBUG:teuthology.orchestra.run:got remote process result: 2
2022-06-23T18:14:02.635 INFO:tasks.workunit:Stopping ['mon/pool_ops.sh', 'mon/crush_ops.sh', 'mon/osd.sh', 'mon/caps.sh'] on client.0...
2022-06-23T18:14:02.635 DEBUG:teuthology.orchestra.run.smithi162:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2022-06-23T18:14:02.855 ERROR:teuthology.run_tasks:Saw exception from tasks.
</code></pre>

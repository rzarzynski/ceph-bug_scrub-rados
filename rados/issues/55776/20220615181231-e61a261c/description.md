Description: rados/objectstore/{backends/ceph_objectstore_tool supported-random-distro$/{ubuntu_18.04}}

/a/yuriw-2022-05-13_14:13:55-rados-wip-yuri3-testing-2022-05-12-1609-octopus-distro-default-smithi/6832682
<pre><code class="text">
2022-05-14T09:55:45.794 INFO:tasks.ceph.osd.3.smithi146.stderr:2022-05-14T09:55:45.791+0000 7f9567743d80 -1 osd.3 49 log_to_monitors {default=true}
2022-05-14T09:55:46.341 INFO:tasks.ceph.osd.3.smithi146.stderr:2022-05-14T09:55:46.339+0000 7f955c3ab700 -1 osd.3 49 set_numa_affinity unable to identify public interface '' numa node: (2) No such file or directory
2022-05-14T09:55:48.347 INFO:tasks.ceph.osd.3.smithi146.stderr:2022-05-14T09:55:48.343+0000 7f9553b9a700 -1 log_channel(cluster) log [ERR] : map e64 had wrong cluster addr ([v2:0.0.0.0:6826/135641,v1:0.0.0.0:6827/135641] != my [v2:172.21.15.146:6826/135641,v1:172.21.15.146:6827/135641])
</code></pre>

Failed one more time in a rerun: /a/yuriw-2022-05-14_14:25:15-rados-wip-yuri3-testing-2022-05-12-1609-octopus-distro-default-smithi/6833288. Then the test passed.

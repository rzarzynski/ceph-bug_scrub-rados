In our testing of reef and squid GA builds, we see the rados cluster throughput drops ~80% with a slow ops on single PG/OSD.
we have a cluster with close to 4400 OSDs and ~130 PGs per OSD, We use EC profile 4:2 for data and all other pools are 4 way replicated.
But as soon as we a slow ops on a cluster we see a nosedive in the cluster throughput and IOPs as seen below.

!clipboard-202504090948-o7i4y.png!


We can reproduce this by artificially injecting a slowness in the network on one of the OSD. below are steps use to reproduce.

Steps to repro the issue
* Run a "rados bench":https://docs.redhat.com/en/documentation/red_hat_ceph_storage/1.3/html/administration_guide/benchmarking_performance#storage_cluster on of the test pool (either replicated or EC) for few minutes
* let the benchmark run for sometime till the throughput and IOPs get stable on the cluster
* Inject the latency on one of the host ( we drained all the OSDs from the host, keeping only single OSD, to mimic the real world behavior of single slow osd) using the command
<pre><code class="shell">
tc qdisc add dev eth0 root netem delay 200ms 20ms
</code></pre>
* You can see within 30 seconds of injecting the delay the throughput and IOPs crashes.


This is our "OSD config":https://gist.github.com/kchheda3/8ab24dbfac98851b9aa894f375c3503d, we are using on our cluster.

Can someone confirm if there is an issue with our config settings or this is an existing behavior for a slow ops

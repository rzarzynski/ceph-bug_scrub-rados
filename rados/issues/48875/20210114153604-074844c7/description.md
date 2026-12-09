<pre>
2021-01-14T08:01:19.187 DEBUG:teuthology.run_tasks:Unwinding manager thrashosds
2021-01-14T08:01:19.211 INFO:tasks.thrashosds:joining thrashosds
...
2021-01-14T15:22:22.582 DEBUG:teuthology.orchestra.run.smithi204:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph pg dump --format=json
...
</pre>

From: /ceph/teuthology-archive/pdonnell-2021-01-13_23:30:53-fs-wip-pdonnell-testing-20210113.220804-distro-basic-smithi/5783562/teuthology.log

The fs workunit failed but I don't think that should cause the OSDThrasher to get stuck during cleanup.

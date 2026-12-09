https://pulpito.ceph.com/yuriw-2023-09-30_15:43:17-rados-wip-yuri6-testing-2023-09-27-0938-quincy-distro-default-smithi/7408015/

<pre>
2023-09-30T16:04:47.360 WARNING:tasks.ceph:Found errors (ERR|WRN|SEC) in cluster log
2023-09-30T16:04:47.360 DEBUG:teuthology.orchestra.run.smithi124:> sudo egrep '\[SEC\]' /var/log/ceph/ceph.log | egrep -v '\(MDS_ALL_DOWN\)' | egrep -v '\(MDS_UP_LESS_THAN_MAX\)' | head -n 1
2023-09-30T16:04:47.375 DEBUG:teuthology.orchestra.run.smithi124:> sudo egrep '\[ERR\]' /var/log/ceph/ceph.log | egrep -v '\(MDS_ALL_DOWN\)' | egrep -v '\(MDS_UP_LESS_THAN_MAX\)' | head -n 1
2023-09-30T16:04:47.387 DEBUG:teuthology.orchestra.run.smithi124:> sudo egrep '\[WRN\]' /var/log/ceph/ceph.log | egrep -v '\(MDS_ALL_DOWN\)' | egrep -v '\(MDS_UP_LESS_THAN_MAX\)' | head -n 1
2023-09-30T16:04:47.399 INFO:teuthology.orchestra.run.smithi124.stdout:1696089770.7079704 mon.a (mon.0) 60 : cluster [WRN] Health check failed: 1 pool(s) do not have an application enabled (POOL_APP_NOT_ENABLED)
</pre>

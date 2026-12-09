description: rados/thrash/{0-size-min-size-overrides/3-size-2-min-size 1-pg-log-overrides/short_pg_log
    2-recovery-overrides/{default} 3-scrub-overrides/{max-simultaneous-scrubs-1} backoff/normal
    ceph clusters/{fixed-4} crc-failures/default d-balancer/read mon_election/connectivity
    msgr-failures/few msgr/async-v1only objectstore/{bluestore/{alloc$/{avl} base mem$/{normal-2}
    onode-segment$/{512K} write$/{v2/{compr$/{yes$/{zstd}} v2}}}} rados supported-random-distro$/{ubuntu_latest}
    thrashers/default thrashosds-health workloads/redirect_set_object}

/a/skanta-2025-10-09_23:38:36-rados-wip-bharath7-testing-2025-10-09-2128-distro-default-smithi/8544059
<pre>
2025-10-10T10:23:24.588 DEBUG:teuthology.orchestra.run.smithi028:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd dump --format=json
...
2025-10-10T10:23:25.852 DEBUG:teuthology.exit:Got signal 15; running 1 handler...
2025-10-10T10:23:25.853 DEBUG:teuthology.task.console_log:Killing console logger for smithi028
2025-10-10T10:23:25.854 DEBUG:teuthology.task.console_log:Killing console logger for smithi065
2025-10-10T10:23:25.855 DEBUG:teuthology.task.console_log:Killing console logger for smithi151
2025-10-10T10:23:25.855 DEBUG:teuthology.task.console_log:Killing console logger for smithi203
2025-10-10T10:23:25.855 DEBUG:teuthology.exit:Finished running handlers
</pre>

I'm not sure how closely the workload matters for this type of error, but I was unable to find any distinct clues to the reason of failure here. There were no cluster logs available.

The same test passed in a rerun here:
https://pulpito.ceph.com/skanta-2025-10-10_10:58:58-rados-wip-bharath7-testing-2025-10-09-2128-distro-default-smithi/8545291/

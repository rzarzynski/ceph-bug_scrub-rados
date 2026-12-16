Problem:
rados bench 512KB
1. recovery_bench = 63MBps   res=45MBps  wgt=25  more than reservation  ???
2. client_bench   = 62MBps   res=90MBps  wgt=70  no satisfy reservation ???
3. best_effort    = 9MBps    res=15MBps  wgt=5   no satisfy reservation


test-case
<pre>
# cat shell/test_512KB_bench.sh
#!/bin/sh

rados --client_is_internal=false --client_sub_type=client --osd_client_op_priority=63 bench 180 write --no-cleanup -p test-pool-0 -t 40 -b 512KB --show-time --no-verify --run-name bw_based_qos_test_20240625162509_10805_20795_test-pool-0_512KB_10_180_client > 512KB_client 2>&1 &
rados --client_is_internal=false --client_sub_type=background_recovery --osd_client_op_priority=23 bench 180 write --no-cleanup -p test-pool-0 -t 40 -b 512KB --show-time --no-verify --run-name bw_based_qos_test_20240625162511_22278_18830_test-pool-0_512KB_10_180_background_recovery > 512KB_recovery 2>&1 &
rados --client_is_internal=false --client_sub_type=background_best_effort --osd_client_op_priority=8 bench 180 write --no-cleanup -p test-pool-0 -t 40 -b 512KB --show-time --no-verify --run-name bw_based_qos_test_20240625162512_3121_3283_test-pool-0_512KB_10_180_background_best_effort > 512KB_best_effort 2>&1 &

wait
</pre>



<pre>
# ceph daemon osd.0 config show |grep osd_mclock
    "osd_mclock_backfill_must_be_recovery": "true",
    "osd_mclock_force_run_benchmark_on_init": "false",
    "osd_mclock_iops_capacity_threshold_hdd": "500.000000",
    "osd_mclock_iops_capacity_threshold_ssd": "80000.000000",
    "osd_mclock_max_capacity_iops_hdd": "200.000000",
    "osd_mclock_max_capacity_iops_ssd": "21500.000000",
    "osd_mclock_max_sequential_bandwidth_hdd": "157286400",
    "osd_mclock_max_sequential_bandwidth_ssd": "1258291200",
    "osd_mclock_override_recovery_settings": "true",
    "osd_mclock_profile": "custom",
    "osd_mclock_scheduler_anticipation_timeout": "0.000000",
    "osd_mclock_scheduler_background_best_effort_lim": "0.100000",
    "osd_mclock_scheduler_background_best_effort_res": "0.100000", //150*0.1=15MBps
    "osd_mclock_scheduler_background_best_effort_wgt": "5",
    "osd_mclock_scheduler_background_recovery_lim": "0.000000",
    "osd_mclock_scheduler_background_recovery_res": "0.300000", //150*0.3=45MBps
    "osd_mclock_scheduler_background_recovery_wgt": "25",
    "osd_mclock_scheduler_client_lim": "0.000000",
    "osd_mclock_scheduler_client_res": "0.600000",              //150*0.6=90MBps
    "osd_mclock_scheduler_client_wgt": "70",
    "osd_mclock_skip_benchmark": "true",
</pre>




<pre>
06/25/2024 04:53:53 PM
Device            r/s     w/s     rMB/s     wMB/s   rrqm/s   wrqm/s  %rrqm  %wrqm r_await w_await aqu-sz rareq-sz wareq-sz  svctm  %util
sdb              0.00   80.00      0.00      0.52     0.00     0.00   0.00   0.00    0.00    0.14   0.01     0.00     6.65   0.14   1.10
sdg              0.00  575.00      0.00    138.75     0.00  1632.00   0.00  73.95    0.00   54.69  30.70     0.00   247.10   1.74 100.00

06/25/2024 04:53:54 PM
Device            r/s     w/s     rMB/s     wMB/s   rrqm/s   wrqm/s  %rrqm  %wrqm r_await w_await aqu-sz rareq-sz wareq-sz  svctm  %util
sdb              0.00   84.00      0.00      0.55     0.00     0.00   0.00   0.00    0.00    0.13   0.01     0.00     6.71   0.13   1.10
sdg              0.00  566.00      0.00    136.25     0.00  1602.00   0.00  73.89    0.00   54.39  30.87     0.00   246.50   1.77 100.00

06/25/2024 04:53:55 PM
Device            r/s     w/s     rMB/s     wMB/s   rrqm/s   wrqm/s  %rrqm  %wrqm r_await w_await aqu-sz rareq-sz wareq-sz  svctm  %util
sdb              0.00   80.00      0.00      0.51     0.00     0.00   0.00   0.00    0.00    0.09   0.01     0.00     6.50   0.09   0.70
sdg              0.00  575.00      0.00    138.75     0.00  1656.00   0.00  74.23    0.00   55.48  31.52     0.00   247.10   1.74 100.00
</pre>

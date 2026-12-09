<pre>
2021-06-08T23:30:12.885 INFO:tasks.workunit.client.0.smithi043.stdout:error in open_pools_parallel (35234)
2021-06-08T23:30:12.886 INFO:tasks.workunit.client.0.smithi043.stderr:+ echo 'error in open_pools_parallel (35234)'
</pre>

<pre>
2021-06-08T23:25:07.882 INFO:tasks.workunit.client.0.smithi043.stdout:                  api_cmd: got: 2021-06-08T23:24:54.056229+0000 mon.b [INF] from='client.? 17      open_pools_parallel: process_1_[35260]: starting.
2021-06-08T23:25:07.883 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_1_[35260]: creating pool ceph_test_rados_open_pools_parallel.smithi043-35236
2021-06-08T23:25:07.883 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_1_[35260]: created object 0...
2021-06-08T23:25:07.883 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_1_[35260]: created object 25...
2021-06-08T23:25:07.884 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_1_[35260]: created object 49...
2021-06-08T23:25:07.884 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_1_[35260]: finishing.
2021-06-08T23:25:07.884 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_1_[35260]: shutting down.
2021-06-08T23:25:07.885 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_2_[35264]: starting.
2021-06-08T23:25:07.885 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_2_[35264]: rados_pool_create.
2021-06-08T23:25:07.885 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_2_[35264]: rados_ioctx_create.
2021-06-08T23:25:07.885 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_2_[35264]: shutting down.
2021-06-08T23:25:07.886 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: *******************************
2021-06-08T23:25:07.886 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_3_[71078]: starting.
2021-06-08T23:25:07.886 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_3_[71078]: creating pool ceph_test_rados_open_pools_parallel.smithi043-35236
2021-06-08T23:25:07.886 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_3_[71078]: rados_write(0.obj) failed with error: -2
2021-06-08T23:25:07.886 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_3_[71078]: finishing.
2021-06-08T23:25:07.887 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: process_3_[71078]: shutting down.
2021-06-08T23:25:07.887 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: *******************************
2021-06-08T23:25:07.887 INFO:tasks.workunit.client.0.smithi043.stdout:      open_pools_parallel: test2: got error: run_until_finished: runnable process_3: got error: [35236] returned exit_status (254) Unknown error 254
2021-06-08T23:25:08.398 INFO:tasks.workunit.cl
</pre>

/ceph/teuthology-archive/yuriw-2021-06-08_18:12:40-rados-wip-yuri7-testing-2021-06-08-0747-octopus-distro-basic-smithi/6160587/teuthology.log

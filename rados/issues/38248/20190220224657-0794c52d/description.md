http://pulpito.ceph.com/dzafman-2019-02-07_22:34:38-rados-wip-dzafman-testing3-distro-basic-smithi/
3564438 3564446 3564448

<pre>
2019-02-08T09:34:45.573 INFO:tasks.workunit.client.0.smithi062.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/pg-split-merge.sh:64: TEST_import_after_merge_and_gap:  ceph-objectstore-tool --data-path td/pg-split-merge/0 --op import --pgid 1.1 --file td/pg-split-merge/1.1
2019-02-08T09:34:46.151 INFO:tasks.workunit.client.0.smithi062.stdout:get_pg_num_history pg_num_history pg_num_history(e222 pg_nums {1={6=2,17=1}} deleted_pools )
2019-02-08T09:34:46.151 INFO:tasks.workunit.client.0.smithi062.stdout:Importing pgid 1.1
2019-02-08T09:34:46.152 INFO:tasks.workunit.client.0.smithi062.stderr:PG export's map 8 is older than OSD's oldest_map 17
2019-02-08T09:34:46.152 INFO:tasks.workunit.client.0.smithi062.stderr: pass --force to proceed anyway (with incomplete PastIntervals)
2019-02-08T09:34:46.650 INFO:tasks.workunit.client.0.smithi062.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/pg-split-merge.sh:67: TEST_import_after_merge_and_gap:  ceph-objectstore-tool --data-path td/pg-split-merge/0 --op remove --pgid 1.0 --force
2019-02-08T09:34:47.190 INFO:tasks.workunit.client.0.smithi062.stdout: marking collection for removal
2019-02-08T09:34:47.190 INFO:tasks.workunit.client.0.smithi062.stdout:setting '_remove' omap key
2019-02-08T09:34:47.191 INFO:tasks.workunit.client.0.smithi062.stdout:finish_remove_pgs 1.0_head removing 1.0
2019-02-08T09:34:48.218 INFO:tasks.workunit.client.0.smithi062.stdout:Remove successful
2019-02-08T09:34:48.721 INFO:tasks.workunit.client.0.smithi062.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/pg-split-merge.sh:68: TEST_import_after_merge_and_gap:  ceph-objectstore-tool --data-path td/pg-split-merge/0 --op import --pgid 1.1 --file td/pg-split-merge/1.1
2019-02-08T09:34:49.249 INFO:tasks.workunit.client.0.smithi062.stdout:get_pg_num_history pg_num_history pg_num_history(e222 pg_nums {1={6=2,17=1}} deleted_pools )
2019-02-08T09:34:49.250 INFO:tasks.workunit.client.0.smithi062.stdout:Importing pgid 1.1
2019-02-08T09:34:49.250 INFO:tasks.workunit.client.0.smithi062.stderr:PG export's map 8 is older than OSD's oldest_map 17
2019-02-08T09:34:49.250 INFO:tasks.workunit.client.0.smithi062.stderr: pass --force to proceed anyway (with incomplete PastIntervals)
2019-02-08T09:34:49.801 INFO:tasks.workunit.client.0.smithi062.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/pg-split-merge.sh:68: TEST_import_after_merge_and_gap:  return 1
2019-02-08T09:34:49.801 INFO:tasks.workunit.client.0.smithi062.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/pg-split-merge.sh:15: run:  return 1
2019-02-08T09:34:49.801 INFO:tasks.workunit.client.0.smithi062.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2017: main:  code=1
</pre>

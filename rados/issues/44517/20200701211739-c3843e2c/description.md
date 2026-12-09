<pre>
2020-03-09T03:02:21.683 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:528: TEST_backfill_multi_partial:  get_num_in_state active+clean
2020-03-09T03:02:21.683 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:44: get_num_in_state:  local state=active+clean
2020-03-09T03:02:21.683 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:45: get_num_in_state:  local expression
2020-03-09T03:02:21.683 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:46: get_num_in_state:  expression+='select(contains("active+clean"))'
2020-03-09T03:02:21.683 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:47: get_num_in_state:  ceph --format json pg dump pgs
2020-03-09T03:02:21.684 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:48: get_num_in_state:  jq '.pg_stats | [.[] | .state | select(contains("active+clean"))] | length'
2020-03-09T03:02:22.043 INFO:tasks.workunit.client.0.smithi043.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:528: TEST_backfill_multi_partial:  '[' 0 '!=' 2 ']'
2020-03-09T03:02:22.043 INFO:tasks.workunit.client.0.smithi043.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:530: TEST_backfill_multi_partial:  echo 'Two PGs should be active+clean after one PG completed backfill'
2020-03-09T03:02:22.043 INFO:tasks.workunit.client.0.smithi043.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:531: TEST_backfill_multi_partial:  expr 0 + 1
2020-03-09T03:02:22.043 INFO:tasks.workunit.client.0.smithi043.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:531: TEST_backfill_multi_partial:  ERRORS=1
2020-03-09T03:02:22.043 INFO:tasks.workunit.client.0.smithi043.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:534: TEST_backfill_multi_partial:  '[' 1 '!=' 0 ']'
2020-03-09T03:02:22.043 INFO:tasks.workunit.client.0.smithi043.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:536: TEST_backfill_multi_partial:  return 1
2020-03-09T03:02:22.044 INFO:tasks.workunit.client.0.smithi043.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-space.sh:37: run:  return 1
</pre>
/a/sage-2020-03-09_01:44:37-rados:standalone-wip-sage2-testing-2020-03-08-1456-distro-basic-smithi/4838496

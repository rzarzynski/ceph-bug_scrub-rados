<pre>
2021-06-29T00:00:04.433 INFO:tasks.workunit.client.0.smithi107.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:121: check_dump_scrubs:  echo '[' '{' '"pgid":' '"1.0",' '"sched_time":' '"2021-06-30T23:59:43.162329+0000",' '"deadline":' '"2021-07-05T23:59:43.162329+0000",' '"forced":' false '}' ']'
2021-06-29T00:00:04.433 INFO:tasks.workunit.client.0.smithi107.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:121: check_dump_scrubs:  jq '.[0].sched_time'
2021-06-29T00:00:04.434 INFO:tasks.workunit.client.0.smithi107.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:121: check_dump_scrubs:  eval 'SCHED_TIME="2021-06-30T23:59:43.162329+0000"'
2021-06-29T00:00:04.434 INFO:tasks.workunit.client.0.smithi107.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:121: check_dump_scrubs:  SCHED_TIME=2021-06-30T23:59:43.162329+0000
2021-06-29T00:00:04.435 INFO:tasks.workunit.client.0.smithi107.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:122: check_dump_scrubs:  echo 2021-06-30T23:59:43.162329+0000
2021-06-29T00:00:04.435 INFO:tasks.workunit.client.0.smithi107.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:122: check_dump_scrubs:  sed 's/\([0-9]*-[0-9]*-[0-9]*\).*/\1/'
2021-06-29T00:00:04.437 INFO:tasks.workunit.client.0.smithi107.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:122: check_dump_scrubs:  date +%Y-%m-%d -d 'now + 2 days'
2021-06-29T00:00:04.438 INFO:tasks.workunit.client.0.smithi107.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:122: check_dump_scrubs:  test 2021-06-30 = 2021-07-01
2021-06-29T00:00:04.438 INFO:tasks.workunit.client.0.smithi107.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:122: check_dump_scrubs:  return 1
2021-06-29T00:00:04.438 INFO:tasks.workunit.client.0.smithi107.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:170: TEST_interval_changes:  return 1
</pre>

/a/yuriw-2021-06-28_17:32:48-rados-wip-yuri2-testing-2021-06-28-0858-pacific-distro-basic-smithi/6239496

did not reproduce in 10 runs - https://pulpito.ceph.com/nojha-2021-06-30_15:57:40-rados:standalone-wip-yuri2-testing-2021-06-28-0858-pacific-distro-basic-smithi/

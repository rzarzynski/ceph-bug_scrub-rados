<pre>
2020-04-16T20:08:15.031 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1457: get_last_scrub_stamp:  local pgid=1.0
2020-04-16T20:08:15.031 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1458: get_last_scrub_stamp:  local sname=last_scrub_stamp
2020-04-16T20:08:15.031 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1459: get_last_scrub_stamp:  ceph --format json pg dump pgs
2020-04-16T20:08:15.031 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1460: get_last_scrub_stamp:  jq -r '.pg_stats | .[] | select(.pgid=="1.0") | .last_scrub_stamp'
2020-04-16T20:08:15.330 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1877: wait_for_scrub:  test '2020-04-16 20:00:56.878896' '>' '2020-04-16 20:00:56.878896'
2020-04-16T20:08:15.330 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1880: wait_for_scrub:  sleep 1
2020-04-16T20:08:16.332 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1876: wait_for_scrub:  (( i++ ))
2020-04-16T20:08:16.332 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1876: wait_for_scrub:  (( i < 300 ))
2020-04-16T20:08:16.333 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1877: wait_for_scrub:  get_last_scrub_stamp 1.0 last_scrub_stamp
2020-04-16T20:08:16.333 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1457: get_last_scrub_stamp:  local pgid=1.0
2020-04-16T20:08:16.333 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1458: get_last_scrub_stamp:  local sname=last_scrub_stamp
2020-04-16T20:08:16.333 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1459: get_last_scrub_stamp:  ceph --format json pg dump pgs
2020-04-16T20:08:16.334 INFO:tasks.workunit.client.0.smithi205.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1460: get_last_scrub_stamp:  jq -r '.pg_stats | .[] | select(.pgid=="1.0") | .last_scrub_stamp'
2020-04-16T20:08:16.629 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1877: wait_for_scrub:  test '2020-04-16 20:00:56.878896' '>' '2020-04-16 20:00:56.878896'
2020-04-16T20:08:16.629 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1880: wait_for_scrub:  sleep 1
2020-04-16T20:08:17.631 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1876: wait_for_scrub:  (( i++ ))
2020-04-16T20:08:17.632 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1876: wait_for_scrub:  (( i < 300 ))
2020-04-16T20:08:17.632 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1882: wait_for_scrub:  return 1
2020-04-16T20:08:17.632 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-snaps.sh:209: TEST_scrub_snaps:  return 1
2020-04-16T20:08:17.632 INFO:tasks.workunit.client.0.smithi205.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-snaps.sh:39: run:  return 1
</pre>

/a/nojha-2020-04-16_18:53:54-rados-wip-yuri2-testing-2020-04-14-1817-nautilus-distro-basic-smithi/4958861/

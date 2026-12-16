<pre>
2021-03-24T19:11:12.800 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:108: TEST_recovery_scrub_1:  for osd in $(seq 0 $(expr $OSDS - 1))
2021-03-24T19:11:12.800 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:110: TEST_recovery_scrub_1:  grep -q 'not scheduling scrubs due to active recovery' td/osd-recovery-scrub/osd.3.log
2021-03-24T19:11:12.801 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:112: TEST_recovery_scrub_1:  found=true
2021-03-24T19:11:12.802 INFO:tasks.workunit.client.0.smithi122.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:113: TEST_recovery_scrub_1:  expr 2 + 1
2021-03-24T19:11:12.804 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:113: TEST_recovery_scrub_1:  count=3
2021-03-24T19:11:12.804 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:116: TEST_recovery_scrub_1:  '[' true = false ']'
2021-03-24T19:11:12.804 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:120: TEST_recovery_scrub_1:  '[' 3 -eq 4 ']'
2021-03-24T19:11:12.805 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:120: TEST_recovery_scrub_1:  return 1
2021-03-24T19:11:12.805 INFO:tasks.workunit.client.0.smithi122.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-recovery-scrub.sh:31: run:  return 1
</pre>

/a/nojha-2021-03-24_17:35:55-rados-wip-38044-distro-basic-smithi/5994449

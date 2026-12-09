/a/lflores-2026-01-23_19:07:45-rados-wip-rocky10-branch-of-the-day-2026-01-23-1769128778-distro-default-trial/15276
<pre>
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[query_scrub_seq]=1576963
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_pg_state]='active+clean'
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_state_has_scrubbing]=false
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_last_duration]=0
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_schedule]='periodic scrub scheduled'
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_schedule_at]='2026-01-24T20:39:06.288086+0000'
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_is_future]=true
2026-01-23T20:39:20.837 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_vs_date]=true
2026-01-23T20:39:20.838 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_reported_epoch]=21
2026-01-23T20:39:20.838 INFO:tasks.workunit.client.0.trial077.stdout:[dmp_seq]=59
2026-01-23T20:39:20.838 INFO:tasks.workunit.client.0.trial077.stdout:)
2026-01-23T20:39:20.848 INFO:tasks.workunit.client.0.trial077.stdout:--> loop:  10 ~ false / 60 / 59  / true / 2026-01-23T20:39:06.288086+0000 / scrub scheduled %%% query_last_duration_neg query_last_duration
2026-01-23T20:39:20.848 INFO:tasks.workunit.client.0.trial077.stdout:key is query_last_duration: negation:1 # expected: 0 # in actual: 0
2026-01-23T20:39:20.849 INFO:tasks.workunit.client.0.trial077.stdout:WaitingAfterScrub : wait_any_cond(): failure. Note: query-active=false
2026-01-23T20:39:20.850 INFO:tasks.workunit.client.0.trial077.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/scrub-helpers.sh:164: wait_any_cond:  return 1
2026-01-23T20:39:20.850 INFO:tasks.workunit.client.0.trial077.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:525: TEST_just_deep_scrubs:  return 1
2026-01-23T20:39:20.850 INFO:tasks.workunit.client.0.trial077.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-test.sh:35: run:  return 1
</pre>

I confirmed that the commit from https://tracker.ceph.com/issues/71801 exists in the build that was tested here, so this is a different issue.

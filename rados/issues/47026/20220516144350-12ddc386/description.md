<pre>
2020-08-15T02:13:43.307 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:87: check:  '[' erasure = erasure ']'
2020-08-15T02:13:43.307 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:89: check:  addp=p
2020-08-15T02:13:43.308 INFO:tasks.workunit.client.0.smithi022.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:92: check:  eval grep '"pg[[]${PG}.*backfilling.*update_calc_stats' '"' '$log' '|' tail -1 '|' sed '"s/.*[)]' '\([[][^' 'p]*\).*$/\1/"'
2020-08-15T02:13:43.308 INFO:tasks.workunit.client.0.smithi022.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:92: check:  grep 'pg[[]1.0.*backfilling.*update_calc_stats '
2020-08-15T02:13:43.308 INFO:tasks.workunit.client.0.smithi022.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:92: check:  tail -1
2020-08-15T02:13:43.308 INFO:tasks.workunit.client.0.smithi022.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:92: check:  sed 's/.*[)] \([[][^ p]*\).*$/\1/'
2020-08-15T02:13:43.310 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:92: check:  UPACT=
2020-08-15T02:13:43.310 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:93: check:  '[' -n '' ']'
2020-08-15T02:13:43.310 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:93: check:  return 1
2020-08-15T02:13:43.311 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:694: TEST_backfill_ec_down_all_out:  return 1
2020-08-15T02:13:43.311 INFO:tasks.workunit.client.0.smithi022.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-backfill-stats.sh:37: run:  return 1
</pre>

/a/teuthology-2020-08-14_07:01:01-rados-master-distro-basic-smithi/5347126

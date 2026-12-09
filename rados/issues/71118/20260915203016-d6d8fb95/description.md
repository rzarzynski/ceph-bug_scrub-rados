/a/skanta-2025-04-25_13:44:10-rados-wip-bharath10-testing-2025-04-25-0722-squid-distro-default-smithi/8259030
<pre>
2025-04-25T17:12:20.251 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:196: TEST_journald_cluster_log_level:  jq .MESSAGE
2025-04-25T17:12:20.253 INFO:tasks.workunit.client.0.smithi050.stderr:No journal files were opened due to insufficient permissions.
2025-04-25T17:12:20.254 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:197: TEST_journald_cluster_log_level:  grep -q 'Client client.admin marked osd.0 out, while it was still marked up' td/mon-cluster-log/journal.log
2025-04-25T17:12:20.255 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:198: TEST_journald_cluster_log_level:  return_code=1
2025-04-25T17:12:20.255 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:199: TEST_journald_cluster_log_level:  '[' 1 -eq 0 ']'
2025-04-25T17:12:20.255 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:204: TEST_journald_cluster_log_level:  '[' 2 -gt 0 ']'
2025-04-25T17:12:20.256 INFO:tasks.workunit.client.0.smithi050.stdout:TEST FAILED WITH 2 ERRORS
2025-04-25T17:12:20.257 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:205: TEST_journald_cluster_log_level:  echo 'TEST FAILED WITH 2 ERRORS'
2025-04-25T17:12:20.257 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:206: TEST_journald_cluster_log_level:  return 1
2025-04-25T17:12:20.257 INFO:tasks.workunit.client.0.smithi050.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-cluster-log.sh:32: run:  return 1
</pre>

Technically found on tentacle, but root cause is common to ceph versions.

*code:*
@  mymsg="this is a test log message $$.$(date)"
  ceph log "$mymsg"
  ceph log last | grep "$mymsg"
@

*ceph log:*
2025-12-05T23:51:08.667887+0000 client.admin (client.6276) 0 : cluster [INF] this is a test log message 42828.Fri Dec  5 11:51:07 PM UTC 2025
2025-12-05T23:51:09.392197+0000 mon.c (mon.2) 759 : cluster [DBG] scrub ok on 0,1,2: ScrubResult(keys {auth=34,config=2,health=13,kv=9,logm=42} crc {auth=348151874,config=692619927,health=2358046931,kv=3824416526,logm=3390656354})

*teuthology log:*
2025-12-05T23:51:07.573 INFO:tasks.workunit.client.0.smithi008.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:774: test_mon_misc:  ceph log 'this is a test log message 42828.Fri Dec  5 11:51:07 PM UTC 2025'
2025-12-05T23:51:09.455 INFO:tasks.workunit.client.0.smithi008.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:775: test_mon_misc:  ceph log last


The test failed because last message was not the one inserted by the test but one about scrub.
It can happen randomly at any time.

Recommendation: do not fix this bug. Keep this tracker open.

/a/yuriw-2020-04-18_19:56:53-rados-wip-yuri4-testing-2020-04-18-1756-nautilus-distro-basic-smithi/4965037

<pre>
2020-04-18T23:09:00.922 INFO:tasks.workunit.client.0.smithi081.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh:697: TEST_repair_statjq '.pg_map.osd_stats[] | select(.osd == 0 ).num_shards_repaired'
2020-04-18T23:09:01.224 INFO:tasks.workunit.client.0.smithi081.stderr:dumped all
2020-04-18T23:09:01.237 INFO:tasks.workunit.client.0.smithi081.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh:697: TEST_repair_statsCOUNT=12
2020-04-18T23:09:01.237 INFO:tasks.workunit.client.0.smithi081.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh:698: TEST_repair_statstest 12 = 13
2020-04-18T23:09:01.237 INFO:tasks.workunit.client.0.smithi081.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh:698: TEST_repair_statsreturn 1
2020-04-18T23:09:01.238 INFO:tasks.workunit.client.0.smithi081.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh:63: run:  return 1
2020-04-18T23:09:01.238 INFO:tasks.workunit.client.0.smithi081.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2142: main:  code=1
2020-04-18T23:09:01.238 INFO:tasks.workunit.client.0.smithi081.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2144: main:  teardown td/osd-scrub-repair 1
</pre>

That's this code.

<pre>
 638     local REPAIRS=26
...
 685     ceph pg $pgid query | jq '.info.stats.stat_sum'                                                                                                                                                                                     
 686     COUNT=$(ceph pg $pgid query | jq '.info.stats.stat_sum.num_objects_repaired')                                                                                                                                                       
 687     test "$COUNT" = "$REPAIRS" || return 1                                                                                                                                                                                              
 688                                                                                                                                                                                                                                         
 689     for osd in $(seq 0 $(expr $OSDS - 1)) ; do                                                                                                                                                                                          
 690       if [ $osd = $other -o $osd = $primary ]; then                                                                                                                                                                                     
 691         repair=$(expr $REPAIRS / 2)                                                                                                                                                                                                     
 692       else                                                                                                                                                                                                                              
 693         repair="0"                                                                                                                                                                                                                      
 694       fi                                                                                                                                                                                                                                
 695                                                                                                                                                                                                                                         
 696       ceph pg dump --format=json-pretty | jq ".pg_map.osd_stats[] | select(.osd == $osd )"                                                                                                                                              
 697       COUNT=$(ceph pg dump --format=json-pretty | jq ".pg_map.osd_stats[] | select(.osd == $osd ).num_shards_repaired")                                                                                                                 
 698       test "$COUNT" = "$repair" || return 1
</pre>

So it looks like we repaired 13 objects but only 12 shards?

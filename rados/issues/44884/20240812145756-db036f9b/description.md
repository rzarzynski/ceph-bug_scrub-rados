<pre>
2020-04-01T03:32:27.708 INFO:teuthology.orchestra.run.smithi189:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph --log-early quorum_status
2020-04-01T03:32:27.771 INFO:tasks.workunit.client.0.smithi138.stderr:weight-set for pool 'barset' already created
2020-04-01T03:32:27.771 INFO:tasks.workunit.client.0.smithi138.stderr:+ ceph osd crush weight-set ls
2020-04-01T03:32:27.772 INFO:tasks.workunit.client.0.smithi138.stderr:+ grep fooset
2020-04-01T03:32:28.081 INFO:teuthology.orchestra.run.smithi189.stdout:{"election_epoch":46,"quorum":[0,1,2],"quorum_names":["b","a","c"],"quorum_leader_name":"b","quorum_age":6,"features":{"quorum_con":"4540138292837744639","quorum_mon":["kraken","luminous","mimic","osdmap-prune","nautilus","octopus","pacific"]},"
2020-04-01T03:32:28.095 INFO:tasks.mon_thrash.ceph_manager:quorum_status is {"election_epoch":46,"quorum":[0,1,2],"quorum_names":["b","a","c"],"quorum_leader_name":"b","quorum_age":6,"features":{"quorum_con":"4540138292837744639","quorum_mon":["kraken","luminous","mimic","osdmap-prune","nautilus","octopus","pacific

2020-04-01T03:32:28.143 INFO:tasks.workunit.client.0.smithi138.stdout:fooset
2020-04-01T03:32:28.143 INFO:tasks.workunit.client.0.smithi138.stderr:+ ceph osd crush weight-set ls
2020-04-01T03:32:28.144 INFO:tasks.workunit.client.0.smithi138.stderr:+ grep barset
2020-04-01T03:32:28.498 DEBUG:teuthology.orchestra.run:got remote process result: 1
</pre>
/a/sage-2020-03-31_23:26:44-rados-wip-sage3-testing-2020-03-31-1656-distro-basic-smithi/4911505

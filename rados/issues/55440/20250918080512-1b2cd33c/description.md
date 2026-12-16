/a/yuriw-2022-04-22_13:56:48-rados-wip-yuri2-testing-2022-04-22-0500-distro-default-smithi/6800338

<pre><code class="text">
found snap mapper error on pg 1.0 oid 1:461f8b5e:::obj16:7 snaps missing in mapper, should be: 1,2,3,4,5,6,7 ...repaired' td/osd-scrub-snaps/osd.0.log

...

2022-04-22T16:57:17.271 INFO:tasks.workunit.client.0.smithi143.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:198: teardown:  rm -fr td/osd-scrub-test
2022-04-22T16:57:17.286 INFO:tasks.workunit.client.0.smithi143.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:199: teardown:  get_asok_dir
2022-04-22T16:57:17.286 INFO:tasks.workunit.client.0.smithi143.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:108: get_asok_dir:  '[' -n '' ']'
2022-04-22T16:57:17.286 INFO:tasks.workunit.client.0.smithi143.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:111: get_asok_dir:  echo /tmp/ceph-asok.552957
2022-04-22T16:57:17.287 INFO:tasks.workunit.client.0.smithi143.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:199: teardown:  rm -rf /tmp/ceph-asok.552957
2022-04-22T16:57:17.288 INFO:tasks.workunit.client.0.smithi143.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:200: teardown:  '[' no = yes ']'
2022-04-22T16:57:17.288 INFO:tasks.workunit.client.0.smithi143.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:207: teardown:  return 0
2022-04-22T16:57:17.289 INFO:tasks.workunit.client.0.smithi143.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:2269: main:  return 1
2022-04-22T16:57:17.290 DEBUG:teuthology.orchestra.run:got remote process result: 1
2022-04-22T16:57:17.291 INFO:tasks.workunit:Stopping ['scrub'] on client.0...
2022-04-22T16:57:17.291 DEBUG:teuthology.orchestra.run.smithi143:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2022-04-22T16:57:17.539 ERROR:teuthology.run_tasks:Saw exception from tasks.
</code></pre>

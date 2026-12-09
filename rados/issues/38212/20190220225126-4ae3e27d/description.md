http://pulpito.ceph.com/dzafman-2019-02-05_11:42:47-rados-wip-zafman-testing2-distro-basic-smithi/3553445

It happened 1 out of 20 standalon/osd runs

<pre>
2019-02-05T21:42:49.435 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-fast-mark-down.sh:54: test_fast_kill:  run_mon td/osd-fast-mark-down a --osd_pool_default_size=3
2019-02-05T21:42:49.435 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:451: run_mon:  local dir=td/osd-fast-mark-down
2019-02-05T21:42:49.436 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:452: run_mon:  shift
2019-02-05T21:42:49.436 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:453: run_mon:  local id=a
2019-02-05T21:42:49.436 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:454: run_mon:  shift
2019-02-05T21:42:49.436 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:455: run_mon:  local data=td/osd-fast-mark-down/a
2019-02-05T21:42:49.436 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:458: run_mon:  ceph-mon --id a --mkfs --mon-data=td/osd-fast-mark-down/a --run-dir=td/osd-fast-mark-down --osd_pool_default_size=3
2019-02-05T21:42:49.484 INFO:tasks.workunit.client.0.smithi113.stderr:2019-02-05 21:42:49.471 7fc870f6c080 -1 failed for service _ceph-mon._tcp
2019-02-05T21:42:49.484 INFO:tasks.workunit.client.0.smithi113.stderr:2019-02-05 21:42:49.471 7fc870f6c080 -1 unable to get monitor info from DNS SRV with service name: ceph-mon
2019-02-05T21:42:49.484 INFO:tasks.workunit.client.0.smithi113.stderr:
2019-02-05T21:42:49.484 INFO:tasks.workunit.client.0.smithi113.stderr:2019-02-05 21:42:49.471 7fc870f6c080 -1 ceph-mon: warning: no initial monitors; must use admin socket to feed hints
2019-02-05T21:42:49.760 INFO:tasks.workunit.client.0.smithi113.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:465: run_mon:  get_asok_path
2019-02-05T21:42:49.760 INFO:tasks.workunit.client.0.smithi113.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:116: get_asok_path:  local name=
2019-02-05T21:42:49.761 INFO:tasks.workunit.client.0.smithi113.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:117: get_asok_path:  '[' -n '' ']'
2019-02-05T21:42:49.761 INFO:tasks.workunit.client.0.smithi113.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:120: get_asok_path:  get_asok_dir
2019-02-05T21:42:49.762 INFO:tasks.workunit.client.0.smithi113.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:108: get_asok_dir:  '[' -n '' ']'
2019-02-05T21:42:49.762 INFO:tasks.workunit.client.0.smithi113.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:111: get_asok_dir:  echo /tmp/ceph-asok.480795
2019-02-05T21:42:49.762 INFO:tasks.workunit.client.0.smithi113.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:120: get_asok_path:  echo '/tmp/ceph-asok.480795/$cluster-$name.asok'
2019-02-05T21:42:49.762 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:465: run_mon:  ceph-mon --id a --osd-failsafe-full-ratio=.99 --mon-osd-full-ratio=.99 --mon-data-avail-crit=1 --mon-data-avail-warn=5 --paxos-propose-interval=0.1 --osd-crush-chooseleaf-type=0 --debug-mon 20 --debug-ms 20 --debug-paxos 20 --chdir= --mon-data=td/osd-fast-mark-down/a '--log-file=td/osd-fast-mark-down/$name.log' '--admin-socket=/tmp/ceph-asok.480795/$cluster-$name.asok' --mon-cluster-log-file=td/osd-fast-mark-down/log --run-dir=td/osd-fast-mark-down '--pid-file=td/osd-fast-mark-down/$name.pid' --mon-allow-pool-delete --mon-osd-backfillfull-ratio .99 --osd_pool_default_size=3
2019-02-05T21:42:49.954 INFO:tasks.workunit.client.0.smithi113.stderr:2019-02-05 21:42:49.951 7f8568b56080 -1 failed for service _ceph-mon._tcp
2019-02-05T21:42:49.954 INFO:tasks.workunit.client.0.smithi113.stderr:2019-02-05 21:42:49.951 7f8568b56080 -1 unable to get monitor info from DNS SRV with service name: ceph-mon
2019-02-05T21:42:49.954 INFO:tasks.workunit.client.0.smithi113.stderr:
2019-02-05T21:42:49.954 INFO:tasks.workunit.client.0.smithi113.stderr:2019-02-05 21:42:49.951 7f8568b56080 -1 ceph-mon: error generating initial monmap: (2) No such file or directory
2019-02-05T21:42:49.967 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:485: run_mon:  return 1
2019-02-05T21:42:49.967 INFO:tasks.workunit.client.0.smithi113.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/osd/osd-fast-mark-down.sh:54: test_fast_kill:  return 1
</pre>

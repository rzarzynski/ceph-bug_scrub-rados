description: rados/singleton/{all/rebuild-mondb mon_election/classic msgr-failures/few
    msgr/async-v1only objectstore/{bluestore/{alloc$/{btree} base mem$/{normal-2} onode-segment$/{512K}
    write$/{v2/{compr$/{yes$/{snappy}} v2}}}} rados supported-random-distro$/{centos_9.stream}}


/a/yuriw-2026-10-14_23:12:40-rados-tentacle-release-distro-default-trial/639320
<pre>
2026-10-15T04:18:44.870 INFO:tasks.ceph.osd.2.trial038.stderr:2026-10-15T04:18:44.869+0000 7f6eabc63900 -1 osd.2 17 log_to_monitors true
2026-10-15T04:18:45.855 INFO:tasks.ceph.osd.2.trial038.stderr:2026-10-15T04:18:45.854+0000 7f6ea319c640 -1 osd.2 17 set_numa_affinity unable to identify public interface '' numa node: (2) No such file or directory 
2026-10-15T04:18:49.233 DEBUG:teuthology.orchestra.run.trial038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 0 ceph --cluster ceph --admin-daemon /var/run/ceph/ceph-osd.2.asok dump_ops_in_flight
2026-10-15T04:18:49.308 INFO:teuthology.orchestra.run.trial038.stdout:{
2026-10-15T04:18:49.309 INFO:teuthology.orchestra.run.trial038.stdout:    "ops": [],
2026-10-15T04:18:49.309 INFO:teuthology.orchestra.run.trial038.stdout:    "num_ops": 0
2026-10-15T04:18:49.309 INFO:teuthology.orchestra.run.trial038.stdout:}
2026-10-15T04:18:49.314 INFO:teuthology.task.full_sequential:In full_sequential, running task radosbench...
2026-10-15T04:18:49.315 INFO:tasks.radosbench:Beginning radosbench...
2026-10-15T04:18:49.315 INFO:tasks.ceph.ceph_manager.ceph:creating pool_name unique_pool_1
2026-10-15T04:18:49.315 DEBUG:teuthology.orchestra.run.trial038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool create unique_pool_1 16
2026-10-15T04:18:49.862 INFO:teuthology.orchestra.run.trial038.stderr:pool 'unique_pool_1' created
2026-10-15T04:18:49.876 DEBUG:teuthology.orchestra.run.trial038:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph osd pool application enable unique_pool_1 rados --yes-i-really-mean-it || true
2026-10-15T04:18:50.864 INFO:teuthology.orchestra.run.trial038.stderr:enabled application 'rados' on pool 'unique_pool_1'
2026-10-15T04:18:51.878 DEBUG:teuthology.orchestra.run.trial038:> /bin/sh -c 'adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage rados --no-log-to-stderr --name=client.0 --pool=unique_pool_1 bench --concurrent-ios=16 --object-size=65536 --block-size=65536 30 write'
2026-10-15T04:18:51.881 INFO:tasks.radosbench:joining radosbench (timing out after 1200s)
2026-10-15T04:18:51.881 INFO:teuthology.orchestra.run:waiting for 1200
2026-10-15T04:18:51.916 INFO:tasks.radosbench.radosbench.0.trial038.stderr:failed to fetch mon config (--no-mon-config to skip)
2026-10-15T04:18:51.916 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-10-15T04:18:51.916 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
</pre>

At almost the same time in mon.a:
<pre>
2026-10-15T04:18:51.914+0000 7f29fa1b8640 10 cephx server client.0: handle_request get_auth_session_key for client.0
2026-10-15T04:18:51.914+0000 7f29fa1b8640 20 cephx keyserverdata: get_auth: client.0
2026-10-15T04:18:51.914+0000 7f29fa1b8640 30 cephx keyserverdata: get_auth: searching extra secrets
2026-10-15T04:18:51.914+0000 7f29fa1b8640  0 cephx server client.0: couldn't find entity name: client.0
2026-10-15T04:18:51.914+0000 7f29fa1b8640  2 mon.a@0(leader) e1 send_reply 0x56379f30f560 0x56379f53d680 auth_reply(proto 2 -13 (13) Permission denied)
2026-10-15T04:18:51.914+0000 7f29fa1b8640  1 -- v1:10.20.193.38:6789/0 --> v1:10.20.193.38:0/1280676592 -- auth_reply(proto 2 -13 (13) Permission denied) -- 0x56379f53d680 con 0x56379f455800
2026-10-15T04:18:51.914+0000 7f29fa1b8640  1 mon.a@0(leader).auth v6 stopping due to failed auth ((13) Permission denied): MonSession(client.? v1:10.20.193.38:0/1280676592 is open , features 0x3f07fffffffdffff (squid))
</pre>

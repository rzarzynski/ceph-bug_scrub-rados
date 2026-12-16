Looks to be like https://tracker.ceph.com/issues/65766 or 72888 but different event but a different test

<pre>
2026-07-18T00:32:08.031 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1651: test_mon_osd:  dump_json='{"osd":0,"uuid":"fe28fc86-2bd7-4c9d-ad51-99a9fdb354e2","up":1,"in":1,"weight":1,"primary_affinity":1,"last_clean_begin":8,"last_clean_end":225,"up_from":226,"up_thru":229,"down_at":224,"lost_at":0,"public_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6800","nonce":4104168411}]},"cluster_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6814","nonce":4105168411}]},"heartbeat_back_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6803","nonce":4104168411}]},"heartbeat_front_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6802","nonce":4104168411}]},"public_addr":"10.20.193.52:6800/4104168411","cluster_addr":"10.20.193.52:6814/4105168411","heartbeat_back_addr":"10.20.193.52:6803/4104168411","heartbeat_front_addr":"10.20.193.52:6802/4104168411","state":["exists","up"]}'
2026-07-18T00:32:08.031 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1652: test_mon_osd:  [[ {"osd":0,"uuid":"fe28fc86-2bd7-4c9d-ad51-99a9fdb354e2","up":1,"in":1,"weight":1,"primary_affinity":1,"last_clean_begin":8,"last_clean_end":225,"up_from":226,"up_thru":229,"down_at":224,"lost_at":0,"public_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6800","nonce":4104168411}]},"cluster_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6814","nonce":4105168411}]},"heartbeat_back_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6803","nonce":4104168411}]},"heartbeat_front_addrs":{"addrvec":[{"type":"v1","addr":"10.20.193.52:6802","nonce":4104168411}]},"public_addr":"10.20.193.52:6800/4104168411","cluster_addr":"10.20.193.52:6814/4105168411","heartbeat_back_addr":"10.20.193.52:6803/4104168411","heartbeat_front_addr":"10.20.193.52:6802/4104168411","state":["exists","up"]} == \{\"\o\s\d\"\:\0\,\"\u\u\i\d\"\:\"\f\e\2\8\f\c\8\6\-\2\b\d\7\-\4\c\9\d\-\a\d\5\1\-\9\9\a\9\f\d\b\3\5\4\e\2\"\,\"\u\p\"\:\1\,\"\i\n\"\:\1\,\"\w\e\i\g\h\t\"\:\1\,\"\p\r\i\m\a\r\y\_\a\f\f\i\n\i\t\y\"\:\1\,\"\l\a\s\t\_\c\l\e\a\n\_\b\e\g\i\n\"\:\8\,\"\l\a\s\t\_\c\l\e\a\n\_\e\n\d\"\:\2\2\5\,\"\u\p\_\f\r\o\m\"\:\2\2\6\,\"\u\p\_\t\h\r\u\"\:\2\2\9\,\"\d\o\w\n\_\a\t\"\:\2\2\4\,\"\l\o\s\t\_\a\t\"\:\0\,\"\p\u\b\l\i\c\_\a\d\d\r\s\"\:\{\"\a\d\d\r\v\e\c\"\:\[\{\"\t\y\p\e\"\:\"\v\1\"\,\"\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\0\"\,\"\n\o\n\c\e\"\:\4\1\0\4\1\6\8\4\1\1\}\]\}\,\"\c\l\u\s\t\e\r\_\a\d\d\r\s\"\:\{\"\a\d\d\r\v\e\c\"\:\[\{\"\t\y\p\e\"\:\"\v\1\"\,\"\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\1\4\"\,\"\n\o\n\c\e\"\:\4\1\0\5\1\6\8\4\1\1\}\]\}\,\"\h\e\a\r\t\b\e\a\t\_\b\a\c\k\_\a\d\d\r\s\"\:\{\"\a\d\d\r\v\e\c\"\:\[\{\"\t\y\p\e\"\:\"\v\1\"\,\"\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\3\"\,\"\n\o\n\c\e\"\:\4\1\0\4\1\6\8\4\1\1\}\]\}\,\"\h\e\a\r\t\b\e\a\t\_\f\r\o\n\t\_\a\d\d\r\s\"\:\{\"\a\d\d\r\v\e\c\"\:\[\{\"\t\y\p\e\"\:\"\v\1\"\,\"\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\2\"\,\"\n\o\n\c\e\"\:\4\1\0\4\1\6\8\4\1\1\}\]\}\,\"\p\u\b\l\i\c\_\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\0\/\4\1\0\4\1\6\8\4\1\1\"\,\"\c\l\u\s\t\e\r\_\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\1\4\/\4\1\0\5\1\6\8\4\1\1\"\,\"\h\e\a\r\t\b\e\a\t\_\b\a\c\k\_\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\3\/\4\1\0\4\1\6\8\4\1\1\"\,\"\h\e\a\r\t\b\e\a\t\_\f\r\o\n\t\_\a\d\d\r\"\:\"\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\2\/\4\1\0\4\1\6\8\4\1\1\"\,\"\s\t\a\t\e\"\:\[\"\e\x\i\s\t\s\"\,\"\u\p\"\]\} ]]
2026-07-18T00:32:08.032 INFO:tasks.workunit.client.0.trial052.stderr://home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1654: test_mon_osd:  ceph osd info
2026-07-18T00:32:08.247 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1654: test_mon_osd:  info_plain='osd.0 up   in  weight 1 up_from 226 up_thru 229 down_at 224 last_clean_interval [8,225) v1:10.20.193.52:6800/4104168411 v1:10.20.193.52:6814/4105168411 exists,up fe28fc86-2bd7-4c9d-ad51-99a9fdb354e2
2026-07-18T00:32:08.247 INFO:tasks.workunit.client.0.trial052.stderr:osd.1 up   in  weight 1 up_from 8 up_thru 229 down_at 0 last_clean_interval [0,0) v1:10.20.193.52:6804/896736897 v1:10.20.193.52:6805/896736897 exists,up c25ca6bc-cc68-4c0f-8a04-94f448b7c700
2026-07-18T00:32:08.247 INFO:tasks.workunit.client.0.trial052.stderr:osd.2 up   in  weight 1 up_from 11 up_thru 229 down_at 0 last_clean_interval [0,0) v1:10.20.193.52:6809/2896240321 v1:10.20.193.52:6810/2896240321 exists,up f2b3f8fa-1c08-4988-bdef-7469be0e58a0'
2026-07-18T00:32:08.248 INFO:tasks.workunit.client.0.trial052.stderr://home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1655: test_mon_osd:  ceph osd dump
2026-07-18T00:32:08.248 INFO:tasks.workunit.client.0.trial052.stderr://home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1655: test_mon_osd:  grep '^osd'
2026-07-18T00:32:08.462 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1655: test_mon_osd:  dump_plain='osd.0 up   in  weight 1 up_from 226 up_thru 231 down_at 224 last_clean_interval [8,225) v1:10.20.193.52:6800/4104168411 v1:10.20.193.52:6814/4105168411 exists,up fe28fc86-2bd7-4c9d-ad51-99a9fdb354e2
2026-07-18T00:32:08.462 INFO:tasks.workunit.client.0.trial052.stderr:osd.1 up   in  weight 1 up_from 8 up_thru 229 down_at 0 last_clean_interval [0,0) v1:10.20.193.52:6804/896736897 v1:10.20.193.52:6805/896736897 exists,up c25ca6bc-cc68-4c0f-8a04-94f448b7c700
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:osd.2 up   in  weight 1 up_from 11 up_thru 229 down_at 0 last_clean_interval [0,0) v1:10.20.193.52:6809/2896240321 v1:10.20.193.52:6810/2896240321 exists,up f2b3f8fa-1c08-4988-bdef-7469be0e58a0'
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1656: test_mon_osd:  [[ osd.0 up   in  weight 1 up_from 226 up_thru 229 down_at 224 last_clean_interval [8,225) v1:10.20.193.52:6800/4104168411 v1:10.20.193.52:6814/4105168411 exists,up fe28fc86-2bd7-4c9d-ad51-99a9fdb354e2
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:osd.1 up   in  weight 1 up_from 8 up_thru 229 down_at 0 last_clean_interval [0,0) v1:10.20.193.52:6804/896736897 v1:10.20.193.52:6805/896736897 exists,up c25ca6bc-cc68-4c0f-8a04-94f448b7c700
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:osd.2 up   in  weight 1 up_from 11 up_thru 229 down_at 0 last_clean_interval [0,0) v1:10.20.193.52:6809/2896240321 v1:10.20.193.52:6810/2896240321 exists,up f2b3f8fa-1c08-4988-bdef-7469be0e58a0 == \o\s\d\.\0\ \u\p\ \ \ \i\n\ \ \w\e\i\g\h\t\ \1\ \u\p\_\f\r\o\m\ \2\2\6\ \u\p\_\t\h\r\u\ \2\3\1\ \d\o\w\n\_\a\t\ \2\2\4\ \l\a\s\t\_\c\l\e\a\n\_\i\n\t\e\r\v\a\l\ \[\8\,\2\2\5\)\ \v\1\:\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\0\/\4\1\0\4\1\6\8\4\1\1\ \v\1\:\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\1\4\/\4\1\0\5\1\6\8\4\1\1\ \e\x\i\s\t\s\,\u\p\ \f\e\2\8\f\c\8\6\-\2\b\d\7\-\4\c\9\d\-\a\d\5\1\-\9\9\a\9\f\d\b\3\5\4\e\2\
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:\o\s\d\.\1\ \u\p\ \ \ \i\n\ \ \w\e\i\g\h\t\ \1\ \u\p\_\f\r\o\m\ \8\ \u\p\_\t\h\r\u\ \2\2\9\ \d\o\w\n\_\a\t\ \0\ \l\a\s\t\_\c\l\e\a\n\_\i\n\t\e\r\v\a\l\ \[\0\,\0\)\ \v\1\:\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\4\/\8\9\6\7\3\6\8\9\7\ \v\1\:\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\5\/\8\9\6\7\3\6\8\9\7\ \e\x\i\s\t\s\,\u\p\ \c\2\5\c\a\6\b\c\-\c\c\6\8\-\4\c\0\f\-\8\a\0\4\-\9\4\f\4\4\8\b\7\c\7\0\0\
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:\o\s\d\.\2\ \u\p\ \ \ \i\n\ \ \w\e\i\g\h\t\ \1\ \u\p\_\f\r\o\m\ \1\1\ \u\p\_\t\h\r\u\ \2\2\9\ \d\o\w\n\_\a\t\ \0\ \l\a\s\t\_\c\l\e\a\n\_\i\n\t\e\r\v\a\l\ \[\0\,\0\)\ \v\1\:\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\0\9\/\2\8\9\6\2\4\0\3\2\1\ \v\1\:\1\0\.\2\0\.\1\9\3\.\5\2\:\6\8\1\0\/\2\8\9\6\2\4\0\3\2\1\ \e\x\i\s\t\s\,\u\p\ \f\2\b\3\f\8\f\a\-\1\c\0\8\-\4\9\8\8\-\b\d\e\f\-\7\4\6\9\b\e\0\e\5\8\a\0 ]]
2026-07-18T00:32:08.463 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:1: test_mon_osd:  rm -fr /tmp/cephtool.PEG
2026-07-18T00:32:08.464 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-07-18T00:32:08.464 INFO:tasks.workunit:Stopping ['cephtool'] on client.0...
2026-07-18T00:32:08.465 DEBUG:teuthology.orchestra.run.trial052:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2026-07-18T00:32:08.789 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/run_tasks.py", line 105, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_ceph-ci_14f2714dc0d2f6612ad3820427d10ba37bd9862f/qa/tasks/workunit.py", line 144, in task
    _spawn_on_all_clients(ctx, refspec, all_tasks, config.get('env'),
  File "/home/teuthworker/src/git.ceph.com_ceph-ci_14f2714dc0d2f6612ad3820427d10ba37bd9862f/qa/tasks/workunit.py", line 292, in _spawn_on_all_clients
    with parallel() as p:
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/parallel.py", line 84, in __exit__
    for result in self:
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/parallel.py", line 98, in __next__
    resurrect_traceback(result)
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/parallel.py", line 30, in resurrect_traceback
    raise exc.exc_info[1]
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/parallel.py", line 23, in capture_traceback
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_ceph-ci_14f2714dc0d2f6612ad3820427d10ba37bd9862f/qa/tasks/workunit.py", line 433, in _run_tests
    remote.run(
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/remote.py", line 596, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/run.py", line 461, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed (workunit test cephtool/test.sh) on trial052 with status 1: 'mkdir -p -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=14f2714dc0d2f6612ad3820427d10ba37bd9862f TESTDIR="/home/ubuntu/cephtest" CEPH_ARGS="--cluster ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 CEPH_MNT=/home/ubuntu/cephtest/mnt.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh'
2026-07-18T00:32:08.794 DEBUG:teuthology.run_tasks:Unwinding manager ceph
2026-07-18T00:32:08.808 INFO:tasks.ceph.ceph_manager.ceph:waiting for clean
2026-07-18T00:32:08.808 DEBUG:teuthology.orchestra.run.trial052:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph pg dump --format=json
2026-07-18T00:32:08.973 INFO:teuthology.orchestra.run.trial052.stdout:
2026-07-18T00:32:08.976 INFO:teuthology.orchestra.run.trial052.stderr:dumped all

│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '4.11', 'version': "0'0", 'reported_seq': 0, 'reported_epoch': 0, 'state': 'unknown', 'last_fresh': '2026-07-18T00:25:18.131185+0000', 'last_change': '2026-07-18T00:25:18.131185+│
│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:PG 3.18 is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '3.18', 'version': "0'0", 'reported_seq': 1, 'reported_epoch': 16, 'state': 'creating+peering', 'last_fresh': '2026-07-18T00:25:17.135524+0000', 'last_change': '2026-07-18T00:25:│
│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:PG 4.1c is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '4.1c', 'version': "0'0", 'reported_seq': 0, 'reported_epoch': 0, 'state': 'unknown', 'last_fresh': '2026-07-18T00:25:18.131185+0000', 'last_change': '2026-07-18T00:25:18.131185+│
│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:PG 4.1b is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.145 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '4.1b', 'version': "0'0", 'reported_seq': 0, 'reported_epoch': 0, 'state': 'unknown', 'last_fresh': '2026-07-18T00:25:18.131185+0000', 'last_change': '2026-07-18T00:25:18.131185+│
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:PG 4.1a is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '4.1a', 'version': "0'0", 'reported_seq': 0, 'reported_epoch': 0, 'state': 'unknown', 'last_fresh': '2026-07-18T00:25:18.131185+0000', 'last_change': '2026-07-18T00:25:18.131185+│
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:PG 3.1d is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '3.1d', 'version': "0'0", 'reported_seq': 1, 'reported_epoch': 16, 'state': 'creating+peering', 'last_fresh': '2026-07-18T00:25:17.136135+0000', 'last_change': '2026-07-18T00:25:│
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:PG 3.1e is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '3.1e', 'version': "0'0", 'reported_seq': 1, 'reported_epoch': 16, 'state': 'creating+peering', 'last_fresh': '2026-07-18T00:25:17.136212+0000', 'last_change': '2026-07-18T00:25:│
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:PG 4.18 is not active+clean                                                                                                                                                                │
│2026-07-18T00:25:22.146 INFO:tasks.ceph.ceph_manager.ceph:{'pgid': '4.18', 'version': "0'0", 'reported_seq': 0, 'reported_epoch': 0, 'state': 'unknown', 'last_fresh': '2026-07-18T00:25:18.131185+0000', 'last_change': '2026-07-18T00:25:18.131185+│
│2026-07-18T00:25:22.388 INFO:tasks.ceph.ceph_manager.ceph:no progress seen, keeping timeout for now                                                                                                                                                  │
│2026-07-18T00:25:25.758 INFO:tasks.ceph.ceph_manager.ceph:clean!                                                                                                                                                                                     │
│2026-07-18T00:25:25.970 INFO:tasks.ceph.ceph_manager.ceph:waiting for mgr available                                                                                                                                                                  │
│2026-07-18T00:25:26.152 INFO:tasks.ceph.ceph_manager.ceph:mgr available!                                                                                                                                                                             │
│2026-07-18T00:25:26.152 INFO:tasks.ceph.ceph_manager.ceph:waiting for all up                                                                                                                                                                         │
│2026-07-18T00:25:26.326 INFO:tasks.ceph.ceph_manager.ceph:all up!                                                                                                                                                                                    │
│2026-07-18T00:25:26.778 INFO:tasks.ceph.ceph_manager.ceph:need seq 47244640260 got 47244640259 for osd.2                                                                                                                                             │
│2026-07-18T00:25:26.779 INFO:tasks.ceph.ceph_manager.ceph:need seq 34359738373 got 34359738372 for osd.1                                                                                                                                             │
│2026-07-18T00:25:26.780 INFO:tasks.ceph.ceph_manager.ceph:need seq 34359738373 got 34359738372 for osd.0                                                                                                                                             │
│2026-07-18T00:25:27.960 INFO:tasks.ceph.ceph_manager.ceph:need seq 47244640260 got 47244640259 for osd.2                                                                                                                                             │
│2026-07-18T00:25:27.961 INFO:tasks.ceph.ceph_manager.ceph:need seq 34359738373 got 34359738372 for osd.1                                                                                                                                             │
│2026-07-18T00:25:28.002 INFO:tasks.ceph.ceph_manager.ceph:need seq 34359738373 got 34359738372 for osd.0                                                                                                                                             │
│2026-07-18T00:25:29.149 INFO:tasks.ceph.ceph_manager.ceph:need seq 34359738373 got 34359738373 for osd.1                                                                                                                                             │
│2026-07-18T00:25:29.149 INFO:tasks.ceph.ceph_manager.ceph:need seq 47244640260 got 47244640260 for osd.2                                                                                                                                             │
│2026-07-18T00:25:29.180 INFO:tasks.ceph.ceph_manager.ceph:need seq 34359738373 got 34359738373 for osd.0                                                                                                                                             │
│2026-07-18T00:25:29.181 INFO:tasks.ceph.ceph_manager.ceph:waiting for clean                                                                                                                                                                          │
│2026-07-18T00:25:29.625 INFO:tasks.ceph.ceph_manager.ceph:clean!                                                                                                                                                                                     │
│2026-07-18T00:25:29.626 INFO:tasks.ceph.ceph_manager.ceph:wait_until_healthy                                                                                                                                                                         │
│2026-07-18T00:25:29.848 INFO:tasks.ceph.ceph_manager.ceph:wait_until_healthy done                                                                                                                                                                    │
│2026-07-18T00:28:53.664 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:762: test_mon_misc:  ceph health detail                                                                      │
│2026-07-18T00:28:54.205 INFO:tasks.workunit.client.0.trial052.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:764: test_mon_misc:  ceph health detail --format xml-pretty                                                  │
│2026-07-18T00:29:03.380 INFO:tasks.ceph.mgr.x.trial052.stderr:ERROR:root:Module 'xmltodict' is not installed.                                                                                                                                        │
│2026-07-18T00:29:04.800 INFO:tasks.ceph.mgr.x.trial052.stderr:ERROR:root:Module 'xmltodict' is not installed.
</pre>

<pre>
2026-07-18T00:33:31.608 DEBUG:teuthology.orchestra.run.trial052:> sudo sysctl -w kernel.core_pattern=core && sudo bash -c 'for f in `find /home/ubuntu/cephtest/archive/coredump -type f`; do file $f | grep -q systemd-sysusers && rm $f || true ; done' && rmdir --ignore-fail-on-non-empty -- /home/ubuntu/cephtest/archive/coredump
2026-07-18T00:33:31.634 INFO:teuthology.orchestra.run.trial052.stdout:kernel.core_pattern = core
2026-07-18T00:33:31.642 DEBUG:teuthology.orchestra.run.trial052:> test -e /home/ubuntu/cephtest/archive/coredump
2026-07-18T00:33:31.686 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-07-18T00:33:31.686 DEBUG:teuthology.run_tasks:Unwinding manager internal.archive
2026-07-18T00:33:31.703 INFO:teuthology.task.internal:Transferring archived files...
2026-07-18T00:33:31.704 DEBUG:teuthology.misc:Transferring archived files from trial052:/home/ubuntu/cephtest/archive to /home/teuthworker/mnt/teuthology/lflores-2026-07-17_23:28:16-rados-wip-lflores-testing-3-2026-07-17-1417-distro-default-trial/374619/remote/trial052
2026-07-18T00:33:31.705 DEBUG:teuthology.orchestra.run.trial052:> sudo tar c -f - -C /home/ubuntu/cephtest/archive -- .
2026-07-18T00:33:31.768 INFO:teuthology.task.internal:Removing archive directory...
2026-07-18T00:33:31.769 DEBUG:teuthology.orchestra.run.trial052:> rm -rf -- /home/ubuntu/cephtest/archive
2026-07-18T00:33:31.801 DEBUG:teuthology.run_tasks:Unwinding manager internal.archive_upload
2026-07-18T00:33:31.815 INFO:teuthology.task.internal:Not uploading archives.
2026-07-18T00:33:31.815 DEBUG:teuthology.run_tasks:Unwinding manager internal.base
2026-07-18T00:33:31.829 INFO:teuthology.task.internal:Tidying up after the test...
2026-07-18T00:33:31.829 DEBUG:teuthology.orchestra.run.trial052:> find /home/ubuntu/cephtest -ls ; rmdir -- /home/ubuntu/cephtest
2026-07-18T00:33:31.845 INFO:teuthology.orchestra.run.trial052.stdout:  1312255      4 drwxr-xr-x   3 ubuntu   ubuntu       4096 Jul 18 00:33 /home/ubuntu/cephtest
2026-07-18T00:33:31.845 INFO:teuthology.orchestra.run.trial052.stdout:  1450583      4 drwxrwxr-x   3 ubuntu   ubuntu       4096 Jul 18 00:25 /home/ubuntu/cephtest/mnt.0
2026-07-18T00:33:31.845 INFO:teuthology.orchestra.run.trial052.stdout:  1450584      4 drwxrwxr-x   3 ubuntu   ubuntu       4096 Jul 18 00:26 /home/ubuntu/cephtest/mnt.0/client.0
2026-07-18T00:33:31.845 INFO:teuthology.orchestra.run.trial052.stdout:  1467209      4 drwxrwxr-x   2 ubuntu   ubuntu       4096 Jul 18 00:28 /home/ubuntu/cephtest/mnt.0/client.0/tmp
2026-07-18T00:33:31.846 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-07-18T00:33:31.846 INFO:teuthology.orchestra.run.trial052.stderr:rmdir: failed to remove '/home/ubuntu/cephtest': Directory not empty
2026-07-18T00:33:31.847 ERROR:teuthology.run_tasks:Manager failed: internal.base
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/run_tasks.py", line 160, in run_tasks
    suppress = manager.__exit__(*exc_info)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/contextlib.py", line 144, in __exit__
    next(self.gen)
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/task/internal/__init__.py", line 53, in base
    run.wait(
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/run.py", line 485, in wait
    proc.wait()
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/run.py", line 161, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_teuthology_3391b3a655520691b72b03481c8591d9784d44e8/teuthology/orchestra/run.py", line 181, in _raise_for_status
    raise CommandFailedError(
teuthology.exceptions.CommandFailedError: Command failed on trial052 with status 1: 'find /home/ubuntu/cephtest -ls ; rmdir -- /home/ubuntu/cephtest'
2026-07-18T00:33:31.849 DEBUG:teuthology.run_tasks:Unwinding manager kernel
2026-07-18T00:33:31.866 DEBUG:teuthology.run_tasks:Unwinding manager console_log
2026-07-18T00:33:31.885 DEBUG:teuthology.run_tasks:Exception was not quenched, exiting: CommandFailedError: Command failed on trial052 with status 1: 'find /home/ubuntu/cephtest -ls ; rmdir -- /home/ubuntu/cephtest'
2026-07-18T00:33:31.891 INFO:teuthology.run:Summary data:
description: rados/singleton-bluestore/{all/cephtool mon_election/connectivity msgr-failures/many
  msgr/async-v1only objectstore/bluestore/{alloc$/{avl} base mem$/{low} onode-segment$/{256K}
  write$/{random/{compr$/{no$/{no}} random}}} rados supported-random-distro/{ubuntu_24.04}}
duration: 727.2412996292114
failure_reason: 'Command failed (workunit test cephtool/test.sh) on trial052 with
  status 1: ''mkdir -p -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp
  && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=14f2714dc0d2f6612ad3820427d10ba37bd9862f
  TESTDIR="/home/ubuntu/cephtest" CEPH_ARGS="--cluster ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin
</pre>

/a/lflores-2026-07-17_23:28:16-rados-wip-lflores-testing-3-2026-07-17-1417-distro-default-trial/374619

Please see the attached AI analysis report using IBM Bob to see what it analysed from the failure

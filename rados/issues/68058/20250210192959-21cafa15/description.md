Problem:

<pre>
$ sudo bin/ceph mon dump
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
2024-09-12T18:12:46.501+0000 7f9e889db640 -1 WARNING: all dangerous and experimental features are enabled.
2024-09-12T18:12:46.513+0000 7f9e889db640 -1 WARNING: all dangerous and experimental features are enabled.
epoch 11
fsid 8000c3d7-e5f2-4a2e-bbfa-ca2837143273
last_changed 2024-09-12T15:41:34.378372+0000
created 2024-09-11T17:35:55.972832+0000
min_mon_release 19 (squid)
election_strategy: 3
stretch_mode_enabled 1
tiebreaker_mon e
disallowed_leaders e
0: [v2:127.0.0.1:40427/0,v1:127.0.0.1:40428/0] mon.a; crush_location {datacenter=dc1,host=host01}
1: [v2:127.0.0.1:40429/0,v1:127.0.0.1:40430/0] mon.b; crush_location {datacenter=dc1,host=host02}
2: [v2:127.0.0.1:40431/0,v1:127.0.0.1:40432/0] mon.c; crush_location {datacenter=dc2,host=host03}
3: [v2:127.0.0.1:40433/0,v1:127.0.0.1:40434/0] mon.d; crush_location {datacenter=dc2,host=host04}
4: [v2:127.0.0.1:40435/0,v1:127.0.0.1:40436/0] mon.e; crush_location {datacenter=dc3,host=host05}
dumped monmap epoch 11

$ sudo /bin/ceph osd pool create new_pool
2024-09-12T18:13:03.125+0000 7f38e206e640 -1 WARNING: all dangerous and experimental features are enabled.

2024-09-12T18:13:03.137+0000 7f38e206e640 -1 WARNING: all dangerous and experimental features are enabled.

Error ENOENT: No suitable CRUSH rule exists, check 'osd pool default crush *' config options
</pre>

<pre>
2021-04-06T15:02:12.602 INFO:tasks.ceph.osd.0.smithi016.stderr:2021-04-06T15:02:12.600+0000 7f6791369700 -1 osd.0 27 get_health_metrics reporting 29 slow ops, oldest is osd_op(client.4419.0:2172 3.17 3.aefb40d7 (undecoded) ondisk+retry+write+known_if_redirected e24)
2021-04-06T15:02:13.610 INFO:tasks.ceph.osd.0.smithi016.stderr:2021-04-06T15:02:13.608+0000 7f6791369700 -1 osd.0 27 get_health_metrics reporting 28 slow ops, oldest is osd_op(client.4419.0:1212 3.1f 3.c717541f (undecoded) ondisk+retry+write+known_if_redirected e27)
2021-04-06T15:02:14.191 INFO:teuthology.orchestra.run.smithi016.stdout:[/build/ceph-17.0.0-2790-g80aaef5b/src/test/libcephsqlite/main.cc:188] sqlite3 error: 10 `disk I/O error': disk I/O error
2021-04-06T15:02:14.192 INFO:teuthology.orchestra.run.smithi016.stdout:/build/ceph-17.0.0-2790-g80aaef5b/src/test/libcephsqlite/main.cc:199: Failure
2021-04-06T15:02:14.192 INFO:teuthology.orchestra.run.smithi016.stdout:Expected equality of these values:
2021-04-06T15:02:14.192 INFO:teuthology.orchestra.run.smithi016.stdout:  0
2021-04-06T15:02:14.193 INFO:teuthology.orchestra.run.smithi016.stdout:  rc
2021-04-06T15:02:14.193 INFO:teuthology.orchestra.run.smithi016.stdout:    Which is: 10
2021-04-06T15:02:14.195 INFO:teuthology.orchestra.run.smithi016.stdout:[  FAILED  ] CephSQLiteTest.InsertBulk4096 (315826 ms)
2021-04-06T15:02:14.195 INFO:teuthology.orchestra.run.smithi016.stdout:[ RUN      ] CephSQLiteTest.InsertBulk
</pre>
/ceph/teuthology-archive/ideepika-2021-04-06_14:26:42-rados-wip-deepika-testing-2021-04-05-0643-distro-basic-smithi/6024579/teuthology.log

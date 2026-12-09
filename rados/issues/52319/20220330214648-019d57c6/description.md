2021-08-17T01:34:43.023 INFO:tasks.workunit.client.0.smithi111.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.WatchNotify2
2021-08-17T01:34:43.023 INFO:tasks.workunit.client.0.smithi111.stdout:         api_watch_notify: watch_notify2_test_errcb cookie 93835321637840 err -107
2021-08-17T01:34:43.023 INFO:tasks.workunit.client.0.smithi111.stdout:         api_watch_notify: /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-7008-ga00b5732/rpm/el8/BUILD/ceph-17.0.0-7008-ga00b5732/src/test/librados/watch_notify.cc:218: Failure
2021-08-17T01:34:43.024 INFO:tasks.workunit.client.0.smithi111.stdout:         api_watch_notify: Expected: (rados_watch_check(ioctx, handle)) > (0), actual: -107 vs 0
2021-08-17T01:34:43.024 INFO:tasks.workunit.client.0.smithi111.stdout:         api_watch_notify: [  FAILED  ] LibRadosWatchNotify.WatchNotify2 (86339 ms)
2021-08-17T01:34:43.024 INFO:tasks.workunit.client.0.smithi111.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.AioWatchNotify2


https://pulpito.ceph.com/yuriw-2021-08-16_21:15:00-rados-wip-yuri-testing-master-8.16.21-distro-basic-smithi/6342072

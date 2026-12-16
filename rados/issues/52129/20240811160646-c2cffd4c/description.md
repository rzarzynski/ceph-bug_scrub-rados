<pre>
2021-08-07T00:38:53.798 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.AioWatchDelete
2021-08-07T00:38:53.798 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify: waiting up to 300 for disconnect notification ...
2021-08-07T00:38:53.798 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify: watch_notify2_test_errcb cookie 94265187284320 err -107
2021-08-07T00:38:53.799 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify: /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/16.2.5-162-g1e51ea2f/rpm/el8/BUILD/ceph-16.2.5-162-g1e51ea2f/src/test/librados/watch_notify.cc:196: Failure
2021-08-07T00:38:53.799 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify: Expected equality of these values:
2021-08-07T00:38:53.799 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify:   -107
2021-08-07T00:38:53.799 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify:   rados_watch_check(ioctx, handle)
2021-08-07T00:38:53.800 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify:     Which is: -2
2021-08-07T00:38:53.800 INFO:tasks.workunit.client.0.smithi029.stdout:         api_watch_notify: [  FAILED  ] LibRadosWatchNotify.AioWatchDelete (3838 ms)
</pre>

/a/sseshasa-2021-08-06_04:49:51-rados-wip-sseshasa2-testing-2021-08-04-1847-pacific-distro-basic-smithi/6323493

We might need a fix similar to https://tracker.ceph.com/issues/47719 for this test too.

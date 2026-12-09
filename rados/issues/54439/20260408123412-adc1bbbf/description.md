/a/yuriw-2022-02-28_21:23:00-rados-wip-yuri-testing-2022-02-28-0823-quincy-distro-default-smithi/6711961
<pre><code class="text">
2022-02-28T22:32:37.285 INFO:tasks.workunit.client.0.smithi073.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.WatchNotify2Multi
2022-02-28T22:32:37.285 INFO:tasks.workunit.client.0.smithi073.stdout:         api_watch_notify: watch_notify2_test_errcb cookie 94173945798704 err -107
2022-02-28T22:32:37.285 INFO:tasks.workunit.client.0.smithi073.stdout:         api_watch_notify: /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.1.0-22-g465157b3/rpm/el8/BUILD/ceph-17.1.0-22-g465157b3/src/test/librados/watch_notify.cc:377: Failure
2022-02-28T22:32:37.286 INFO:tasks.workunit.client.0.smithi073.stdout:         api_watch_notify: Expected: (rados_watch_check(ioctx, handle1)) > (0), actual: -107 vs 0
2022-02-28T22:32:37.286 INFO:tasks.workunit.client.0.smithi073.stdout:         api_watch_notify: [  FAILED  ] LibRadosWatchNotify.WatchNotify2Multi (60215 ms)
</code></pre

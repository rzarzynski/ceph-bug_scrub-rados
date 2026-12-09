/a/lflores-2022-05-09_14:54:06-rados-wip-55077-octopus-distro-default-smithi/6828789
<pre><code class="text">
2022-05-09T15:35:08.160 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.AioWatchDelete2
2022-05-09T15:35:08.160 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: watch_notify2_test_errcb cookie 94747565304192 err -107
2022-05-09T15:35:08.161 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: waiting up to 30 for disconnect notification ...
2022-05-09T15:35:08.161 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/15.2.16-87-g7f781e26/rpm/el8/BUILD/ceph-15.2.16-87-g7f781e26/src/test/librados/watch_notify.cc:595: Failure
2022-05-09T15:35:08.161 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: Value of: rados_watch_check_err == -ENOTCONN || rados_watch_check_err == -ENOENT
2022-05-09T15:35:08.161 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify:   Actual: false
2022-05-09T15:35:08.162 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: Expected: true
2022-05-09T15:35:08.162 INFO:tasks.workunit.client.0.smithi080.stdout:         api_watch_notify: Where rados_watch_check_err = 605
</code></pre>

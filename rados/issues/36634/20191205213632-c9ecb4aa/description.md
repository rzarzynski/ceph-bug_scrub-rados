<pre>
2018-10-30T15:03:35.632 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.WatchNotify2Timeout
2018-10-30T15:03:35.632 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: watch_notify2_test_cb from 4487 notify_id 184683593730 cookie 33829680
2018-10-30T15:03:35.636 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: watch_notify2_test_errcb cookie 33829680 err -110
2018-10-30T15:03:35.636 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: watch_notify2_test_cb from 4487 notify_id 197568495619 cookie 33829680
2018-10-30T15:03:35.637 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: watch_notify2_test_cb from 4487 notify_id 201863462916 cookie 33829680
2018-10-30T15:03:35.638 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: /build/ceph-14.0.0-4682-g78efc77/src/test/librados/watch_notify.cc:684: Failure
2018-10-30T15:03:35.638 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: Expected: (rados_watch_check(ioctx, handle)) > (0), actual: -110 vs 0
2018-10-30T15:03:35.639 INFO:tasks.workunit.client.0.smithi153.stdout:         api_watch_notify: [  FAILED  ] LibRadosWatchNotify.WatchNotify2Timeout (6004 ms)
</pre>
/a/sage-2018-10-30_05:25:17-rados-wip-sage2-testing-2018-10-29-2124-distro-basic-smithi/3203140

client is remote/smithi153/log/ceph-client.admin.19840.log

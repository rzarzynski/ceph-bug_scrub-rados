/a/yuriw-2023-06-22_20:29:56-rados-wip-yuri3-testing-2023-06-22-0812-reef-distro-default-smithi/7313032
<pre><code class="text">
2023-06-23T11:51:47.296 INFO:tasks.workunit.client.0.smithi067.stdout:         api_watch_notify: [ RUN      ] LibRadosWatchNotify.AioNotify
2023-06-23T11:51:47.296 INFO:tasks.workunit.client.0.smithi067.stdout:         api_watch_notify: watch_notify2_test_errcb_aio_reconnect cookie 94426326520144 err -107
2023-06-23T11:51:47.296 INFO:tasks.workunit.client.0.smithi067.stdout:         api_watch_notify: malloc(): unaligned tcache chunk detected
2023-06-23T11:51:47.337 INFO:tasks.workunit.client.0.smithi067.stderr:bash: line 1: 117336 Aborted                 (core dumped) ceph_test_rados_api_watch_notify 2>&1
2023-06-23T11:51:47.338 INFO:tasks.workunit.client.0.smithi067.stderr:     117337 Done                    | tee ceph_test_rados_api_watch_notify.log
2023-06-23T11:51:47.338 INFO:tasks.workunit.client.0.smithi067.stderr:     117338 Done                    | sed "s/^/         api_watch_notify: /"
2023-06-23T11:51:47.340 INFO:tasks.workunit.client.0.smithi067.stdout:error in api_watch_notify (117333)
2023-06-23T11:51:47.340 INFO:tasks.workunit.client.0.smithi067.stderr:+ echo 'error in api_watch_notify (117333)'
</code></pre>

There is a coredump available under /a/yuriw-2023-06-22_20:29:56-rados-wip-yuri3-testing-2023-06-22-0812-reef-distro-default-smithi/7313032/remote/smithi067/coredump.

/a/yuriw-2024-02-28_22:53:11-rados-wip-yuri2-testing-2024-02-16-0829-reef-distro-default-smithi/7576303
<pre><code class="text">
2024-02-29T00:17:48.953 INFO:tasks.workunit.client.0.smithi003.stdout:              api_tier_pp: checking for 188pleWrite
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stdout:                  api_aio: [       OK ] LibRadosAioEC.SimpleWrite (68572 ms)
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stdout:                  api_aio: [ RUN      ] LibRadosAioEC.WaitForComplete
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stdout:                  api_aio: [       OK ] LibRadosAioEC.WaitForComplete (7219 ms)
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stdout:                  api_aio: [ RUN      ] LibRadosAioEC.RoundTrip
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stdout:                  api_aio: [       OK ] LibRadosAioEC.RoundTrip (17817 ms)
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stdout:                  api_aio: [ RUN      ] LibRadosAioEC.RoundTrip2
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stderr:bash: line 1: 40233 Alarm clock             ceph_test_rados_api_aio 2>&1
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stderr:     40235 Done                    | tee ceph_test_rados_api_aio.log
2024-02-29T00:17:48.954 INFO:tasks.workunit.client.0.smithi003.stderr:     40236 Done                    | sed "s/^/                  api_aio: /"
2024-02-29T05:30:03.276 INFO:tasks.workunit.client.0.smithi003.stderr:++ cleanup
2024-02-29T05:30:03.298 INFO:tasks.workunit.client.0.smithi003.stderr:++ pkill -P 40162
2024-02-29T05:30:03.299 DEBUG:teuthology.orchestra.run:got remote process result: 124
2024-02-29T05:30:03.299 INFO:tasks.workunit.client.0.smithi003.stderr:++ true
2024-02-29T05:30:03.300 INFO:tasks.workunit:Stopping ['rados/test.sh'] on client.0...
</code></pre>

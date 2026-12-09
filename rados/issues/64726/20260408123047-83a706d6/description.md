/a/yuriw-2024-03-04_20:52:58-rados-reef-release-distro-default-smithi/7581519
<pre><code class="text">
2024-03-04T22:46:09.484 INFO:tasks.workunit.client.0.smithi081.stdout:               api_aio_pp: [ RUN      ] LibRadosAioEC.MultiWritePP
2024-03-04T22:46:09.485 INFO:tasks.workunit.client.0.smithi081.stderr:bash: line 1: 40556 Alarm clock             ceph_test_rados_api_aio_pp 2>&1
2024-03-04T22:46:09.485 INFO:tasks.workunit.client.0.smithi081.stderr:     40559 Done                    | tee ceph_test_rados_api_aio_pp.log
2024-03-04T22:46:09.485 INFO:tasks.workunit.client.0.smithi081.stderr:     40560 Done                    | sed "s/^/               api_aio_pp: /"
2024-03-04T23:12:14.647 INFO:tasks.ceph.mon.b.smithi143.stderr:==00:01:19:34.643 34496==
2024-03-04T23:12:14.647 INFO:tasks.ceph.mon.b.smithi143.stderr:==00:01:19:34.643 34496== Exit program on first error (--exit-on-first-error=yes)
2024-03-04T23:12:14.747 INFO:tasks.ceph.mon.b.smithi143.stderr:daemon-helper: command failed with exit status 42
2024-03-05T03:54:47.728 INFO:tasks.workunit.client.0.smithi081.stderr:++ cleanup
2024-03-05T03:54:47.778 INFO:tasks.workunit.client.0.smithi081.stderr:++ pkill -P 40463
2024-03-05T03:54:47.828 DEBUG:teuthology.orchestra.run:got remote process result: 124
2024-03-05T03:54:47.828 INFO:tasks.workunit.client.0.smithi081.stderr:++ true
2024-03-05T03:54:47.829 INFO:tasks.workunit:Stopping ['rados/test.sh'] on client.0...
</code></pre>

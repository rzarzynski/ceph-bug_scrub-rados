/a/yuriw-2024-01-09_20:55:51-rados-quincy-distro-default-smithi/7510390
<pre><code class="text">
2024-01-10T06:03:37.493 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp: [ RUN      ] LibRadosPoolIsInSelfmanagedSnapsMode.FreshInstance
2024-01-10T06:03:37.493 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp: /home/jenkins-build/build/workspace/ceph-dev-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.2.7-268-g6441305d/rpm/el8/BUILD/ceph-17.2.7-268-g6441305d/src/test/librados/snapshots_cxx.cc:515: Failure
2024-01-10T06:03:37.493 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp: Expected equality of these values:
2024-01-10T06:03:37.494 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp:   0
2024-01-10T06:03:37.494 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp:   cluster2.pool_is_in_selfmanaged_snaps_mode(pool_name)
2024-01-10T06:03:37.494 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp:     Which is: -2
2024-01-10T06:03:37.494 INFO:tasks.workunit.client.0.smithi077.stdout:         api_snapshots_pp: [  FAILED  ] LibRadosPoolIsInSelfmanagedSnapsMode.FreshInstance (5938 ms)
</code></pre>

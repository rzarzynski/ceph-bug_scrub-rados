From http://pulpito.ceph.com/nojha-2019-08-07_00:01:13-rados-wip-bluestore-monitor-allocations-distro-basic-smithi/4189788/

<pre>
2019-08-07T02:17:24.889 INFO:tasks.workunit.client.0.smithi136.stdout:              api_tier_pp: /home/jenkins-build/build/workspace/ceph-dev-new-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/huge/release/15.0.0-3539-g7f0376c/rpm/el7/BUILD/ceph-15.0.0-3539-g7f0376c/src/test/librados/tier_cxx.cc:3294: Failure
2019-08-07T02:17:24.889 INFO:tasks.workunit.client.0.smithi136.stdout:              api_tier_pp: Expected equality of these values:
2019-08-07T02:17:24.889 INFO:tasks.workunit.client.0.smithi136.stdout:              api_tier_pp:   0
2019-08-07T02:17:24.889 INFO:tasks.workunit.client.0.smithi136.stdout:              api_tier_pp:   completion->get_return_value()
2019-08-07T02:17:24.889 INFO:tasks.workunit.client.0.smithi136.stdout:              api_tier_pp:     Which is: -22
2019-08-07T02:17:24.889 INFO:tasks.workunit.client.0.smithi136.stdout:              api_tier_pp: [  FAILED  ] LibRadosTwoPoolsPP.ManifestUnset (3027 ms)
</pre>

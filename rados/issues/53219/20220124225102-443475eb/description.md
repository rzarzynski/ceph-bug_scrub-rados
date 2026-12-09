<pre>
2021-11-10T17:58:05.520 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp: [ RUN      ] LibRadosTwoPoolsPP.ManifestRollbackRefcount
2021-11-10T17:58:05.520 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp: require_osd_release = quincy
2021-11-10T17:58:05.520 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp: /home/jenkins-build/build/workspace/ceph-dev-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos8/DIST/centos8/MACHINE_SIZE/gigantic/release/17.0.0-8935-ged18f0aa/rpm/el8/BUILD/ceph-17.0.0-8935-ged18f0aa/src/test/librados/tier_cxx.cc:193: Failure
2021-11-10T17:58:05.520 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp: Value of: src_refcount == expected_refcount
2021-11-10T17:58:05.521 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp:   Actual: false
2021-11-10T17:58:05.521 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp: Expected: true
2021-11-10T17:58:05.521 INFO:tasks.workunit.client.0.smithi053.stdout:              api_tier_pp: [  FAILED  ] LibRadosTwoPoolsPP.ManifestRollbackRefcount (425014 ms)
</pre>
/a/sage-2021-11-10_16:44:53-orch:cephadm-master-distro-basic-smithi/6496428
description: orch:cephadm/thrash/{0-distro/centos_8.2_container_tools_3.0 1-start
  2-thrash 3-tasks/rados_api_tests fixed-2 msgr/async root}

Probably a race with the redirect code.

From http://qa-proxy.ceph.com/teuthology/yuriw-2018-06-22_03:31:56-rados-wip-yuri3-testing-2018-06-22-0010-luminous-distro-basic-smithi/2688358/teuthology.log :

<pre>
2018-06-22T04:59:49.133 INFO:tasks.workunit.client.0.smithi019.stdout:                 api_tier: [ RUN      ] LibRadosTwoPoolsPP.SetRedirectRead
2018-06-22T04:59:49.133 INFO:tasks.workunit.client.0.smithi019.stdout:                 api_tier: /build/ceph-12.2.5-512-g4f14965/src/test/librados/tier.cc:2798: Failure
2018-06-22T04:59:49.133 INFO:tasks.workunit.client.0.smithi019.stdout:                 api_tier:       Expected: 0
2018-06-22T04:59:49.133 INFO:tasks.workunit.client.0.smithi019.stdout:                 api_tier: To be equal to: completion->get_return_value()
2018-06-22T04:59:49.134 INFO:tasks.workunit.client.0.smithi019.stdout:                 api_tier:       Which is: -2
2018-06-22T04:59:49.134 INFO:tasks.workunit.client.0.smithi019.stdout:                 api_tier: [  FAILED  ] LibRadosTwoPoolsPP.SetRedirectRead (5013 ms)
</pre>

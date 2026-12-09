Test description: rados/thrash/{0-size-min-size-overrides/2-size-2-min-size.yaml 1-pg-log-overrides/normal_pg_log.yaml clusters/{fixed-2.yaml openstack.yaml} hobj-sort.yaml msgr-failures/fastclose.yaml msgr/random.yaml objectstore/filestore-xfs.yaml rados.yaml thrashers/morepggrow.yaml workloads/rados_api_tests.yaml}

log excerpt:

<pre>
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio: [ RUN      ] LibRadosAioEC.IsCompletePP
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio: test/librados/aio.cc:2426: Failure
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio: Value of: my_completion2->get_return_value()
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio:   Actual: -2
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio: Expected: (int)sizeof(buf)
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio: Which is: 128
2018-04-08T08:00:16.081 INFO:tasks.workunit.client.0.smithi159.stdout:                  api_aio: [  FAILED  ] LibRadosAioEC.IsCompletePP (7008 ms)
</pre>

Full log: http://qa-proxy.ceph.com/teuthology/smithfarm-2018-04-08_07:30:43-rados-wip-jewel-backports-distro-basic-smithi/2371118/teuthology.log

Reproducible? DUNNO

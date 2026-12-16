<pre>
2021-04-19T01:44:37.828 INFO:tasks.rados.rados.0.smithi093.stdout:2838:  writing smithi09337594-433 from 736437 to 1471575 tid 1
2021-04-19T01:44:37.831 INFO:tasks.rados.rados.0.smithi093.stdout:2838:  writing smithi09337594-433 from 2176090 to 2336437 tid 2
2021-04-19T01:44:37.832 INFO:tasks.rados.rados.0.smithi093.stdout:2839: delete oid 351 current snap is 188
2021-04-19T01:44:37.848 INFO:tasks.rados.rados.0.smithi093.stdout:2839: done (3 left)
2021-04-19T01:44:37.849 INFO:tasks.rados.rados.0.smithi093.stdout:2840: write oid 343 current snap is 188
2021-04-19T01:44:37.849 INFO:tasks.rados.rados.0.smithi093.stdout:2840:  seq_num 1093 ranges {770051=485636,1776701=511047}
2021-04-19T01:44:37.855 INFO:tasks.rados.rados.0.smithi093.stdout:2840:  writing smithi09337594-343 from 770051 to 1255687 tid 1
2021-04-19T01:44:37.862 INFO:tasks.rados.rados.0.smithi093.stdout:2840:  writing smithi09337594-343 from 1776701 to 2287748 tid 2
2021-04-19T01:44:37.862 INFO:tasks.rados.rados.0.smithi093.stdout:2836:  expect (ObjNum 946 snap 133 seq_num 946)
2021-04-19T01:44:38.433 INFO:tasks.rados.rados.0.smithi093.stdout:2836: done (3 left)
2021-04-19T01:44:38.433 INFO:tasks.rados.rados.0.smithi093.stdout:2841: read oid 104 snap -1
2021-04-19T01:44:38.433 INFO:tasks.rados.rados.0.smithi093.stdout:2841:  expect (ObjNum 1085 snap 182 seq_num 1085)
2021-04-19T01:44:38.434 INFO:tasks.rados.rados.0.smithi093.stdout:2842: copy_from oid 321 from oid 165 current snap is 188
2021-04-19T01:44:38.434 INFO:tasks.rados.rados.0.smithi093.stdout:2840:  finishing write tid 1 to smithi09337594-343
2021-04-19T01:44:38.434 INFO:tasks.rados.rados.0.smithi093.stdout:2838:  finishing write tid 2 to smithi09337594-433
2021-04-19T01:44:38.434 INFO:tasks.rados.rados.0.smithi093.stdout:2838:  finishing write tid 1 to smithi09337594-433
</pre>
/a/sage-2021-04-18_22:27:23-rados-wip-sage-testing-2021-04-18-1607-distro-basic-smithi/6056848
description: rados/thrash/{0-size-min-size-overrides/3-size-2-min-size 1-pg-log-overrides/short_pg_log
  2-recovery-overrides/{more-partial-recovery} backoff/peering_and_degraded ceph clusters/{fixed-2
  openstack} crc-failures/default d-balancer/crush-compat mon_election/classic msgr-failures/fastclose
  msgr/async-v2only objectstore/bluestore-bitmap rados supported-random-distro$/{centos_8}
  thrashers/morepggrow thrashosds-health workloads/cache-snaps}

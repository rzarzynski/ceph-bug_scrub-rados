3/3 Test #132: unittest_mon_monmap ..............***Failed    0.14 sec
Running main() from gmock_main.cc
[==========] Running 2 tests from 1 test suite.
[----------] Global test environment set-up.
[----------] 2 tests from MonMapBuildInitial
[ RUN      ] MonMapBuildInitial.build_initial_mon_host_from_dns
mon.noname-a addrs v2:158.69.68.141:3300/0 priority 0 weight 0
mon.noname-a-legacy addrs v1:158.69.68.141:6789/0 priority 0 weight 0
[       OK ] MonMapBuildInitial.build_initial_mon_host_from_dns (32 ms)
[ RUN      ] MonMapBuildInitial.build_initial_mon_host_from_dns_fail
unable to parse addrs in 'ceph.noname'
/home/jenkins/workspace/ceph-octopus/src/test/mon/MonMap.cc:238: Failure
Expected equality of these values:
  r
    Which is: -2
  -22
[  FAILED  ] MonMapBuildInitial.build_initial_mon_host_from_dns_fail (32 ms)
[----------] 2 tests from MonMapBuildInitial (64 ms total)

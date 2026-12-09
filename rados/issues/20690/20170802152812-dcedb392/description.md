In an automated test, we see PGs in unknown state, yet "ceph -s" reports HEALTH_OK. The test sees HEALTH_OK and proceeds to mount cephfs, but this fails:

https://paste2.org/hj4yzUb5

This appears to be a regression introduced by https://github.com/ceph/ceph/pull/15643/

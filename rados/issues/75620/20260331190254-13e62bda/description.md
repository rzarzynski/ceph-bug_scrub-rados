Problem:
Other pools are prevented from scaling up if one pool exceeds the total autoscaler budget calculated from mon_target_pg_per_osd

Solution:
Create a HEALTH_WARNING
https://docs.ceph.com/en/latest/rados/operations/health-checks/
https://github.com/ceph/ceph/blob/main/src/mon/OSDMap.cc

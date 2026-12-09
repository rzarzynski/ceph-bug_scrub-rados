There is no point in indefinitely waiting when pg of an object is inactive. It is appropriate to cancel the op in such scenarios. Also, this tunable should be configurable from the ceph.conf to enable or disable this feature.

Downstream request - https://bugzilla.redhat.com/show_bug.cgi?id=2112122

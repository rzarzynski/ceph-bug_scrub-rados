Over seven years ago we pinned valgrind to only run on centos via https://github.com/ceph/ceph/commit/c7893283cd5a8a3a1683865e7fbbf1df339eaa17

This was reversed everywhere except under rados/verify and then Sage added https://github.com/ceph/ceph/commit/344ff7f0ef5c38f6c7b5619a9c74122e892cbbd3 to pin (not ping) verify to a certain centos.

This means we don't have coverage for other, supported distros.

https://github.com/ceph/ceph/pull/39710 is an example of how this was resolved for the fs validator several years ago and 0fad609d4dca01335abda6c48ae2663a8fd15494 rolled it back for rgw so rados is lagging.

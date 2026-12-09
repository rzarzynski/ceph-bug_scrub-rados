At the moment, ceph uses the primary copy to repair an inconsistent pg. This is not always a good choice, if there has been a previous disk-error, write error or something else discovered by a deep-scrub.
It would be better, if
1) ceph could be told, which copy to replicate from as an option to "ceph pg repair"
2) ceph would automatically exclude a copy, which fails the tests performed by a deep-scrub

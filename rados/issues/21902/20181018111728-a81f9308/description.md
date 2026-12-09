This will avoid some memory copy to prepare data for rados.

But this requires cython>=0.20, see

https://github.com/ceph/ceph/pull/18488

Centos 7.4 currently still ship 0.19. We need first to drop support of cython 0.19.

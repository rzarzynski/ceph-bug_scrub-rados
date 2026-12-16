Design Doc: https://github.com/ceph/ceph/pull/69313

EC pools currently have three related limitations that make them unsuitable for encrypted workloads (RBD with LUKS, CephFS with fscrypt):

* SPARSE_READ is unreliable — all regions are reported as allocated regardless of actual physical allocation state.
* MAPEXT is not supported — the operation returns -EOPNOTSUPP on EC pools entirely.
* Allocation state is not preserved across recovery — when a shard is reconstructed from parity, the OSD cannot distinguish an explicitly-written zero block from a hole. Zero blocks written by the client may be silently deallocated after recovery.

The third point is a hard blocker for encryption: LUKS ciphertext can legitimately encrypt to all-zero bytes. After a recovery event, those regions would be reported as holes, corrupting the encrypted volume from the client's perspective.

This tracker covers the work to fix all three issues, enabling EC pools to be used reliably as data pools for encrypted RBD images and CephFS volumes.

After looking at https://github.com/ceph/ceph/pull/36989 I realized that after the first read error all the other get saved by block_for_clean().  If backfill and recovery is already going, I assume that adding the information into the pg log will get it handled before leaving backfill or recovery.

This should be tested.

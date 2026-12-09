It would be nice to have pool flags for nobackfill, norecover, norebalance -- which match the functionality of their cluster-wide counterparts.
Example use-case:
- adding capacity to a very large S3 cluster. the bulk of the data is in the default.rgw.buckets.data pool.
- in the intermediate step of adding new hosts, the norebalance flag is useful to avoid uselessly moving data around. 
- it would be convenient to set norebalance on default.rgw.buckets.data -- so that this pool doesn't move around, but the other pools like index etc all move quickly (having very little data).

We already do this for noscrub/nodeep-scrub -- do the same.

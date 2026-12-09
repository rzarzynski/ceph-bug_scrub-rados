Env:ceph version is 10.2.9, os is rhel7.8,and kernerl version is ' 3.13.0-86-generic'

1、cereat some rados objects that data size is 0 and the size of omap kv is more than osd_recovery_max_chunk.
2、remake primary osd filesystem(xfs), and start to backfill.
3、when backfill completed, getting these objects return Input/Output error.

log:recovery_info: ObjectRecoveryInfo(21:d77904fc:::e2336c08476d42aa8a56c619e776d1a1:head@3703'1012961, size: 1, copy_subset: [0~1], clone_subset: {}), after_progress: ObjectRecoveryProgress(!first, data_recovered_to:1, *data_complete:true, omap_recovered_to:ff019bc0-51bf-4711-b807-4394d27767da.841816.90_group-dynamics-media-72cdec7d-57d4-3c0c-b303-a12396f38014.user.rgw.x-amz-meta-iobs-meta-file-name, omap_complete:false*), before_progress: ObjectRecoveryProgress(first, data_recovered_to:0, data_complete:false, omap_recovered_to:, omap_complete:false))])

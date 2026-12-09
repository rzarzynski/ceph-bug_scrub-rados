<pre>
2019-10-26T19:04:29.342 INFO:tasks.workunit.client.0.mira118.stderr:+ rmdir store_test_fuse_mnt
2019-10-26T19:04:29.346 INFO:tasks.workunit.client.0.mira118.stderr:rmdir: failed to remove ‘store_test_fuse_mnt’: No such file or directory
2019-10-26T19:04:29.346 INFO:tasks.workunit.client.0.mira118.stderr:+ true
2019-10-26T19:04:29.347 INFO:tasks.workunit.client.0.mira118.stderr:+ mkdir store_test_fuse_mnt
2019-10-26T19:04:29.347 INFO:tasks.workunit.client.0.mira118.stderr:+ export CEPH_ARGS=--enable_experimental_unrecoverable_data_corrupting_features=bluestore
2019-10-26T19:04:29.348 INFO:tasks.workunit.client.0.mira118.stderr:+ CEPH_ARGS=--enable_experimental_unrecoverable_data_corrupting_features=bluestore
2019-10-26T19:04:29.348 INFO:tasks.workunit.client.0.mira118.stderr:+ ceph-objectstore-tool --no-mon-config --op mkfs --data-path store_test_fuse_dir --type bluestore
2019-10-26T19:04:29.376 INFO:tasks.workunit.client.0.mira118.stderr:did not load config file, using default settings.
2019-10-26T19:04:29.378 INFO:tasks.workunit.client.0.mira118.stderr:2019-10-26T19:04:29.370+0000 7f53122c0600 -1 Errors while parsing config file!
2019-10-26T19:04:29.378 INFO:tasks.workunit.client.0.mira118.stderr:2019-10-26T19:04:29.370+0000 7f53122c0600 -1 parse_file: filesystem error: cannot get file size: No such file or directory [ceph.conf]
2019-10-26T19:04:29.378 INFO:tasks.workunit.client.0.mira118.stderr:2019-10-26T19:04:29.370+0000 7f53122c0600 -1 WARNING: the following dangerous and experimental features are enabled: bluestore
2019-10-26T19:04:30.668 INFO:tasks.workunit.client.0.mira118.stdout:waiting for store_test_fuse_mnt/type to appear
2019-10-26T19:04:30.668 INFO:tasks.workunit.client.0.mira118.stderr:+ test -e store_test_fuse_mnt/type
2019-10-26T19:04:30.669 INFO:tasks.workunit.client.0.mira118.stderr:+ echo waiting for store_test_fuse_mnt/type to appear
2019-10-26T19:04:30.669 INFO:tasks.workunit.client.0.mira118.stderr:+ sleep 1
2019-10-26T19:04:30.669 INFO:tasks.workunit.client.0.mira118.stderr:+ ceph-objectstore-tool --no-mon-config --op fuse --data-path store_test_fuse_dir --mountpoint store_test_fuse_mnt
2019-10-26T19:04:30.686 INFO:tasks.workunit.client.0.mira118.stderr:did not load config file, using default settings.
2019-10-26T19:04:30.955 INFO:tasks.workunit.client.0.mira118.stdout:mounting fuse at store_test_fuse_mnt ...
2019-10-26T19:04:31.670 INFO:tasks.workunit.client.0.mira118.stderr:+ test -e store_test_fuse_mnt/type
2019-10-26T19:04:31.670 INFO:tasks.workunit.client.0.mira118.stderr:+ umask 0
2019-10-26T19:04:31.671 INFO:tasks.workunit.client.0.mira118.stderr:+ grep bluestore store_test_fuse_mnt/type
2019-10-26T19:04:31.673 INFO:tasks.workunit.client.0.mira118.stdout:bluestore
2019-10-26T19:04:31.673 INFO:tasks.workunit.client.0.mira118.stderr:+ mkdir store_test_fuse_mnt/meta
2019-10-26T19:04:31.675 INFO:tasks.workunit.client.0.mira118.stderr:+ test -e store_test_fuse_mnt/meta/bitwise_hash_start
2019-10-26T19:04:31.675 INFO:tasks.workunit.client.0.mira118.stderr:+ test -d store_test_fuse_mnt/meta/all
2019-10-26T19:04:31.675 INFO:tasks.workunit.client.0.mira118.stderr:+ test -d store_test_fuse_mnt/meta/by_bitwise_hash
2019-10-26T19:04:31.676 INFO:tasks.workunit.client.0.mira118.stderr:+ mkdir store_test_fuse_mnt/meta/all/#-1:7b3f43c4:::osd_superblock:0#
2019-10-26T19:04:31.677 INFO:tasks.workunit.client.0.mira118.stderr:mkdir: cannot create directory ‘store_test_fuse_mnt/meta/all/#-1:7b3f43c4:::osd_superblock:0#’: No such file or directory
2019-10-26T19:04:31.680 DEBUG:teuthology.orchestra.run:got remote process result: 1
</pre>


 /a//kchai-2019-10-26_15:51:16-rados-wip-kefu-testing-2019-10-26-1857-distro-basic-mira/4447759

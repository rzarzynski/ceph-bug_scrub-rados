The problem may be observed with the recently added backfill-toofull test when it runs with bluestore-comp-lz4. When calculating the expected backfillfull ratio the test uses compressed data, i.e. what is actually stored on the disk, while the osd reservation check uses uncompressed data statistics.

Although the test may be updated to pass this scenario, the osd behavior may be not correct in this case. Consider a case when compression is enabled and data has high compression ratio (> 2). In this case we may face a situation when backfill will be "backfillfull" rejected while the osd will still have more than a half of the space available.

[1] https://pulpito.ceph.com/trociny-2021-10-08_15:57:02-rados-master-distro-basic-smithi/

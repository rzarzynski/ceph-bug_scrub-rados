After enabling ec overwrite, the object of the data pool is unfounded

Hello there,
I have a cluster, using ceph 14.2.7, ec overwrite is turned on, the metadata pool is called metadata (replicate pool), and the data pool is called data (ec pool).
Considering the cost, ec overwrite is enabled on the data pool, so that the metadata of rbd can be stored in the replicate pool and the data can be stored in the ec pool.

But some pg unfounded appears in the case of long-running,
** attachment1.txt

There is a large number of osd IDs, 2147483647.
Restart the ceph.target 3 problem pg, which is not displayed in the ceph health detail. This is when I turned on scrub and deep-scrub and waited for some time for other problems pg
** attachment2.txt

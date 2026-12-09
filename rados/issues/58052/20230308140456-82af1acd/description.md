I have a pool that was/is being used in a CephFS.  I have migrated all of the files off of the pool and was preparing to remove it.  But even after a day of the pool being empty (zero objects), it still shows as consuming space.  It also shows statistics for objects under compression:

<pre>
POOL_NAME                          USED  OBJECTS  CLONES    COPIES  MISSING_ON_PRIMARY  UNFOUND  DEGRADED    RD_OPS       RD    WR_OPS       WR  USED COMPR  UNDER COMPR
...
CephFS-Erasure-ByOSD-D4F2-Data  6.3 GiB        0       0         0                   0        0         0   5971837  5.9 TiB   2495150   39 GiB     365 MiB      730 MiB
...
</pre>

I recently added about a dozen OSDs and it is going to take another day or so for that re-balancing to finish.  Is it possible that this is because things are still re-balancing?

I tried a few things to see if I could figure out what was going on:

<pre>
rbd -p CephFS-Erasure-ByOSD-D4F2-Data du
#No results.
</pre>

<pre>
rados -p CephFS-Erasure-ByOSD-D4F2-Data ls
#No results.
</pre>

I also made sure that there was nothing leftover from any benchmarks:
<pre>
rados -p CephFS-Erasure-ByOSD-D4F2-Data cleanup
#No change.
</pre>

This pool was only used for CephFS and was not used for any block devices, nor have I used any snapshots.

The cluster started out as 17.2.3 but is currently running 17.2.4.

I would like to remove this pool, but I am not sure if it is safe to do so.  I am not sure if I have run into some sort of an orphaning issue, or if this is just the statistics not calculating correctly.

Thanks!

Hello,

I created an RGW with erasure coding, and one of my buckets has used around 23 GB. However, the front-end and pool size only show 231 MB used.


erasure_code profile
~~~
crush-device-class=hdd
crush-failure-domain=host
crush-root=default
jerasure-per-chunk-alignment=false
k=4
m=2
plugin=jerasure
technique=reed_sol_van
w=8
~~~

Usage
~~~

--- RAW STORAGE ---
CLASS     SIZE    AVAIL     USED  RAW USED  %RAW USED
hdd    655 TiB  655 TiB  9.2 GiB   9.2 GiB          0
ssd     42 TiB   42 TiB   14 GiB    14 GiB       0.03
TOTAL  697 TiB  697 TiB   23 GiB    23 GiB          0

--- POOLS ---
POOL                           ID  PGS   STORED  OBJECTS     USED  %USED  MAX AVAIL
.mgr                            1    1  100 MiB       25  301 MiB      0     13 TiB
.rgw.root                       2   32   13 KiB       24  276 KiB      0     13 TiB
IND-Mumbai.rgw.log              3   32  282 KiB      354  2.4 MiB      0     13 TiB
IND-Mumbai.rgw.control          4   32      0 B        8      0 B      0     13 TiB
IND-Mumbai.rgw.meta             5   32   28 KiB      155  1.5 MiB      0     13 TiB
IND-Mumbai.rgw.buckets.data     6   32  154 MiB    3.28k  231 MiB      0    415 TiB
IND-Mumbai.rgw.buckets.index    7   32  214 KiB      165  214 KiB      0     13 TiB
IND-Mumbai.rgw.buckets.non-ec   8   32  102 KiB       40  609 KiB      0     13 TiB

POOL_NAME                         USED  OBJECTS  CLONES  COPIES  MISSING_ON_PRIMARY  UNFOUND  DEGRADED   RD_OPS       RD   WR_OPS       WR  USED COMPR  UNDER COMPR
.mgr                           301 MiB       25       0      75                   0        0         0    19122   19 MiB    38749  823 MiB         0 B          0 B
.rgw.root                      276 KiB       24       0      72                   0        0         0     7724  8.7 MiB      107   75 KiB         0 B          0 B
IND-Mumbai.rgw.buckets.data    231 MiB     3283       0   19698                   0        0         0     4403   43 MiB    40033  156 MiB         0 B          0 B
IND-Mumbai.rgw.buckets.index   504 KiB      165       0     495                   0        0         0    80743   65 MiB    25343  8.4 MiB         0 B          0 B
IND-Mumbai.rgw.buckets.non-ec  843 KiB       40       0     120                   0        0         0     3194  2.3 MiB      791  626 KiB         0 B          0 B
IND-Mumbai.rgw.control             0 B        8       0      24                   0        0         0        0      0 B        0      0 B         0 B          0 B
IND-Mumbai.rgw.log             2.4 MiB      354       0    1062                   0        0         0  9470656  8.9 GiB  6558649  804 MiB         0 B          0 B
IND-Mumbai.rgw.meta            1.5 MiB      155       0     465                   0        0         0    86871   64 MiB     1771  593 KiB         0 B          0 B

total_objects    4054
total_used       23 GiB
total_avail      697 TiB
total_space      697 TiB

~~~

Bucket size
~~~
   "usage": {
        "rgw.main": {
            "size": 23714653893,
            "size_actual": 23714697216,
            "size_utilized": 93178806,
            "size_kb": 23158842,
            "size_kb_actual": 23158884,
            "size_kb_utilized": 90995,
            "num_objects": 676
        },
~~~

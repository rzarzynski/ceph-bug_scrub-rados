After creating some new PGs, I notice that the 'numpg' and associated counters don't reflect the newly increased PG counts (although they do increase by a few).

<pre>
ceph osd pool set rbd pg_num 128

</pre>
<pre>
# ceph pg stat
v9684: 256 pgs: 256 active+clean; 8458 MB data, 12235 MB used, 2778 GB / 2790 GB avail; 54420 kB/s wr, 107 op/s
</pre>

<pre>
pdsh> ceph --admin-daemon /var/run/ceph/ceph-osd* perf dump | grep numpg_primary
gravel3:       "numpg_primary": 79,
gravel2:       "numpg_primary": 46,
gravel1:       "numpg_primary": 68,
</pre>

(79 + 46 + 68 is 193.  There were 192 PGs before creating new ones, afterwards there should be 256)

Waited about 5 minutes to see if the values corrected themselves, no joy.

The values catch up when I either:

* Restart the OSDs
* Make some change to the OSD map (I happen to use a pool rename to poke it)

The num_pg* counters are getting set in OSD::consume_map(), so I wonder if there is some better place to update them to keep them fresh?

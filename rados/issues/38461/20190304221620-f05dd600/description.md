http://docs.ceph.com/docs/mimic/rados/operations/add-or-rm-osds says:

<pre>


Note

Sometimes, typically in a “small” cluster with few hosts (for instance with a small testing cluster), the fact to take out the OSD can spawn a CRUSH corner case where some PGs remain stuck in the active+remapped state. If you are in this case, you should mark the OSD in with:

    ceph osd in {osd-num}

to come back to the initial state and then, instead of marking out the OSD, set its weight to 0 with:

    ceph osd crush reweight osd.{osd-num} 0

After that, you can observe the data migration which should come to its end. The difference between marking out the OSD and reweighting it to 0 is that in the first case the weight of the bucket which contains the OSD is not changed whereas in the second case the weight of the bucket is updated (and decreased of the OSD weight). The reweight command could be sometimes favoured in the case of a “small” cluster.
</pre>

But I have checked, on Mimic 13.2.4 both commands yield exactly the same result. I have checked text diff of output of `osd df tree` command. All weights (except for OSD I touched) were not changed using both commands. Therefore, either update documentation or fix bug.

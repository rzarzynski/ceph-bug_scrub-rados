the pg has only one primary osd:

<pre><code class="c">
# ceph pg ls |grep ^2.fff
2.fff        0        0         0       0        0           0          0 1683 active+clean   10h 1113603'126006 1282104:1222675   [25]p25   [25]p25 2021-03-01T01:01:52.386205+0800 2021-02-25T01:03:19.085962+0800

</code></pre>

osd.25 logs after execute `ceph pg repair 2.fff`:

<pre><code class="c">
ceph-osd.25.log-20210224:4151:2021-02-23T10:28:54.687+0800 7f2d92e70700  0 log_channel(cluster) log [DBG] : 2.fff repair starts
ceph-osd.25.log-20210224:4152:2021-02-23T10:34:12.770+0800 7f2d92e70700 -1 log_channel(cluster) log [ERR] : 2.fff repair : stat mismatch, got 29235/29236 objects, 0/0 clones, 29235/29236 dirty, 0/0 omap, 0/0 pinned, 0/0 hit_set_archive, 0/0 whiteouts, 9712558080/9712689152 bytes, 0/0 manifest objects, 0/0 hit_set_archive bytes.
ceph-osd.25.log-20210224:4153:2021-02-23T10:34:12.770+0800 7f2d92e70700 -1 log_channel(cluster) log [ERR] : 2.fff repair 1 errors, 1 fixed
ceph-osd.25.log-20210224:4328:2021-02-23T10:51:49.893+0800 7f2d92e70700  0 log_channel(cluster) log [DBG] : 2.fff repair starts
ceph-osd.25.log-20210224:4396:2021-02-23T10:57:06.264+0800 7f2d92e70700  0 log_channel(cluster) log [DBG] : 2.fff repair ok, 0 fixed

</code></pre>

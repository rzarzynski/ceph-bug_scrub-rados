The MDS has a nice feature that it prints out the rss and other memory stats every couple seconds at debug level 2.
<pre>
2022-03-10T22:13:50.779+0100 7f00f85aa700  2 mds.0.cache Memory usage:  total 6652188, rss 5644928, heap 331992, baseline 307416, 599334 / 1484019 inodes have caps, 629138 caps, 0.423942 caps per inode
</pre>

Similar logging for the OSD (and MON, less urgently) would be ultra useful when debugging things like #53729

The MDS uses a MemoryModel class, see MDCache::check_memory_usage, so this should be pretty easy to copy.

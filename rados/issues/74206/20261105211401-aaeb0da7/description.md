external tools such as upmap-remapped create upmaps using the cli. 
they need to throttle themselves, because creating upmaps this way churns through lots of osdmaps.

it would be better if we could add many upmaps in one command, e.g.
<pre>
ceph osd pg-upmap-items <pgid> <id|osd.id> <id|osd.id> ... <pgid2> <id|osd.id> <id|osd.id> ...
ceph osd rm-pg-upmap-items <pgid> <pgid2> ...
</pre>

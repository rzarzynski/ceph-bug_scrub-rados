http://pulpito.ceph.com/jspray-2017-05-23_22:31:39-fs-master-distro-basic-smithi/1222407

<pre>
2017-05-24T01:43:02.620 INFO:tasks.ceph:Scrubbing terminated -- not all pgs were active and clean.
</pre>

I can see some of them are stuck in creating state.

I see this from OSDs:
<pre>
2017-05-24T01:31:22.064 INFO:tasks.ceph.osd.2.smithi112.stderr:2017-05-24 01:31:22.066087 7f991b05c700 -1 osd.2 5 monmap REQUIRE_LUMINOUS is NOT set; must upgrade all monitors to Luminous or later before Luminous OSDs will boot
</pre>

Which is bizarre because this is *not* an upgrade test, everything should be master.

Some kind of mon bug?

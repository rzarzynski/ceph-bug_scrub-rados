In the OSD capability grammar, @all@ is a synonym for @*@: @wildcard = (lit('*') | lit("all"))@ (@src/osd/OSDCap.cc:450@), used for @tag@ keys and values (:461-462). Nothing requires a word boundary after @all@, so a value that begins with @all@ matches the wildcard and the parse fails on the rest of the word.

On Reef 18.2.8:

<pre>
# ceph auth add client.ctl mon 'allow r' osd 'allow rw tag cephfs data=myfs'
added key for client.ctl
# ceph auth add client.test mon 'allow r' osd 'allow rw tag cephfs data=allfs'
Error EINVAL: osd capability parse failed, stopped at 'fs' of 'allow rw tag cephfs data=allfs'
</pre>

Main has the same grammar (checked at 823744a3b1b). @ceph fs authorize@ builds its OSD cap from the file system name (@src/mon/AuthMonitor.cc:2002-2004@), and @mon_auth_validate_all_caps@ defaults to true, so it is likely to refuse any file system whose name begins with @all@, such as @allfs@ or @alldata@. I haven't tried that path, because it needs a file system with such a name.

Found while writing https://github.com/ceph/ceph/pull/74485 (#83682).

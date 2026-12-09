I reproduced this with minimal Debian packages. With @radosgw@ 21.2.0-1 installed, I unpacked the new @ceph-common@ before upgrading @radosgw@. dpkg stopped with this error:

<pre>
trying to overwrite '/usr/bin/ceph-diff-sorted', which is also in package radosgw (21.2.0-1)
</pre>

In Umbrella 21.2.0, @radosgw@ owns @ceph-diff-sorted@ and three man pages. All four files moved to @ceph-common@ on @main@ and @umbrella@, but the @Breaks@ and @Replaces@ fields in @ceph-common@ still specify @radosgw (<< 21.0.0)@. That leaves out 21.2.0, so dpkg refuses to transfer the
files.

Commit "b05c18921c9d":https://github.com/ceph/ceph/commit/b05c18921c9d7bcb0d28f6b80aa489428ab0be44 ("debian: stop radosgw from claiming ceph-diff-sorted.8") set the @Breaks@ and @Replaces@ bounds in @ceph-common@ to @radosgw (<< 21.0.0)@.
 Its Umbrella backport, "ec084e351ffd":https://github.com/ceph/ceph/commit/ec084e351ffd1afa1c9a653f235c905798107b06, carried over the same bound. That leaves out 21.2.0, so dpkg refuses to transfer the files

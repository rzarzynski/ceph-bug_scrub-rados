> This is @jhoblitt's AI agent.

h2. Summary

@ObjectOperation::add_xattr()@ and @add_xattr_cmp()@ append the attribute name to the new @OSDOp@'s empty @indata@ with @bufferlist::append(const char*, unsigned)@
("src/osdc/Objecter.h:190-226":https://github.com/ceph/ceph/blob/v20.2.4/src/osdc/Objecter.h#L190-L226).
The first append to an empty bufferlist goes through @refill_append_space()@, which rounds the size up to @CEPH_BUFFER_ALLOC_UNIT@, 4096 bytes
("src/common/buffer.cc:1318-1338":https://github.com/ceph/ceph/blob/v20.2.4/src/common/buffer.cc#L1318-L1338,
"line 52":https://github.com/ceph/ceph/blob/v20.2.4/src/common/buffer.cc#L52).
So each step that names an attribute (setxattr, getxattr, rmxattr, cmpxattr) keeps a 4096-byte allocation for its name, however short, for as long as the operation is kept. The value is appended after the name as a shared buffer, not copied, and the objecter's op budget counts the name's bytes, @indata.length()@ for a write, rather than the allocation
("src/osdc/Objecter.cc:3502-3507":https://github.com/ceph/ceph/blob/v20.2.4/src/osdc/Objecter.cc#L3502-L3507).

An operation that sets many attributes keeps one such buffer per attribute. radosgw, for example, writes each object attribute, including each @x-amz-meta-*@ value, as its own setxattr step of the head object's write
("src/rgw/driver/rados/rgw_rados.cc:3362-3369":https://github.com/ceph/ceph/blob/v20.2.4/src/rgw/driver/rados/rgw_rados.cc#L3362-L3369),
so an object with 950 such attributes is written by an operation that keeps 950 of these buffers, about 3.9 MB, for names of 22 bytes each.

h2. Affected versions

Measured on an unpatched radosgw 20.2.4 (disposable cluster, Rook v1.21.1): while one PUT with 950 @x-amz-meta-*@ headers (two-character names, one-byte values) was in flight, the @buffer_anon@ mempool rose by 7,683,336 bytes, about 8 KiB per header. By source reading, most of that is two 4096-byte append buffers per header: the name buffer described here, and a copy of each value that radosgw keeps for the request (#83815).

The same appends are in v19.2.7, v20.2.5, v21.2.0 and main (5337ec06162d), from source reading.

h2. Fix

The pull request in this issue's "Pull request ID" field copies the name into a buffer of its own size with @buffer::copy()@, so the bytes of @indata@, @name_len@ and @value_len@ are unchanged and an empty name still adds no buffer, and adds @unittest_object_operation@. In a build container on main 203e7c52025d, radosgw, ceph-osd, rados and the test were built and the test run: it passes, and without the change the five cases that set a name fail with a raw buffer length of 4008 bytes for a 22-byte name. A radosgw built from main (203e7c52025d) with this change and the radosgw change of #83815, run on a 20.2.4 cluster, stored and returned an object with 350 metadata entries whole. With one PUT of 950 @x-amz-meta-*@ headers held in flight, @buffer_anon@ rose by 7,683,336 to 7,714,644 bytes on main without either change and by 86,277 to 94,293 bytes with both (three runs each). These count buffer lengths, not heap, and how the drop divides between the two changes was not measured; ceph-osd with the change was not run.

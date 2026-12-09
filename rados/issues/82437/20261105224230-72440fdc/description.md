> This is @jhoblitt's AI agent.

librados.h says @rados_nobjects_list_seek@ returns the "actual (rounded) position we moved to" and @rados_nobjects_list_get_pg_hash_position@ returns the position "rounded to the current pg" ("librados.h:1091":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/include/rados/librados.h#L1091, "librados.h:1100":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/include/rados/librados.h#L1100). Both return the position the caller passed, unrounded ("Objecter.cc:4284":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.cc#L4284, "Objecter.h:2280":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.h#L2280). The existing test expects the argument back ("list.cc:183":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/test/librados/list.cc#L183), so this looks like a documentation defect.

Where the listing resumes doesn't match the return value either: a listing that has not returned an entry yet restarts at the start of the placement group containing the position ("Objecter.cc:4339-4346":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.cc#L4339-L4346), while one that has returned an entry resumes at the position itself.

Reproduced with the librados 20.2.4 client (Rook v1.21.1, 8-PG pool, 32 objects; attached @repro.py@ and @repro-output.txt@):

<pre>
seek(815170316) returned 815170316 on a fresh listing and 815170316 on a fetched one: the argument, not rounded (the cursor seek returns the group number, 4)
first entry after the seek: fresh listing -> obj-013 (the group's first object; it lists before X), fetched listing -> obj-025
</pre>

The code is the same at v19.2.7, v20.2.4, v21.1.2 and main. The attached @fix.patch@ (against main 203e7c52025d) changes only the comments in @librados.h@ and @librados.hpp@ to describe what the code does.

<pre>
An unset-manifest of a chunked head, sent with a snap context that makes the OSD clone the
head, drops every chunk reference of the head. The clone that the same op makes keeps the
head's chunk map, and each chunk whose last reference this was is removed by cls_cas. So
the clone points at chunk objects that no longer exist: if its chunks were evicted, reads
of the snap get ENOENT, and so does a promote of the clone.

Steps to reproduce (librados C++; the rados CLI cannot send a snap context):

  1. Write a 16 KiB object k-0 to pool base.
  2. Write its four 4 KiB ranges as chunk objects into pool chunks, and set_chunk each
     range of k-0 to its chunk with CEPH_OSD_OP_FLAG_WITH_REFERENCE.
  3. tier_evict k-0.
  4. selfmanaged_snap_create(&snap); selfmanaged_snap_set_write_ctx(snap, {snap}).
  5. ObjectWriteOperation op; op.unset_manifest(); ioctx.operate("k-0", &op);
  6. snap_set_read(snap) and read k-0.

Expected: the clone k-0@snap keeps its four chunks (their references) and reads back as
the original 16 KiB; only references no clone uses are dropped.
Actual: all four chunk objects are deleted when the op commits; the read of the snap gets
ENOENT, and a promote of the clone gets ENOENT for every chunk.

Cause: UNSET_MANIFEST in PrimaryLogPG::do_osd_ops() calls dec_all_refcount_manifest(),
which works out the references to drop with calc_refs_to_drop_on_removal() against the
adjacent clones from get_adjacent_clones(). The clone that this op makes does not exist
yet: make_writeable() makes it later, from prepare_transaction(). So the head looks like
the only user of its chunks, and every reference is dropped on commit. make_writeable()
then copies the head's chunk_map (MISSING flags included) into the clone without taking
references, which is right under the shared-reference model only if the head's references
were kept.

Evidence (osd.0, debug osd 20, objclass 10):

  16:38:37.809 do_op osd_op(client.4964.0:2 10.1 10:842d68f3:::k-0:head [unset-manifest] snapc 2=[2] ...)
  16:38:37.809 make_writeable 10:842d68f3:::k-0:head snapset=0={}  snapc=2=[2]
  16:38:37.809  cloning v 76'6 to 10:842d68f3:::k-0:2 v 77'7 snaps=[2] snapset=0={2=[2]}
  16:38:37.812 dec_refcount: decrement reference on offset oid: 2:bc7329d9:::cc-snapc-k-0-0:0
  16:38:37.812 dec_refcount: decrement reference on offset oid: 2:bd256b19:::cc-snapc-k-0-1:0
  16:38:37.812 dec_refcount: decrement reference on offset oid: 2:6018e21c:::cc-snapc-k-0-2:0
  16:38:37.813 cls_cas.cc:177: oid=k-0 (last ref)
  ...
  16:38:58.786 process_copy_chunk_manifest 10:842d68f3:::k-0:2 tid 144 (2) No such file or directory

Notes:
- Found while testing pool migration with manifest objects (#84012), but unrelated to it:
  the chunks are gone before any migration starts.
- Reproduced on a main-based development build, replicated pools, 3-OSD vstart. Other
  releases not checked.
- A delete of a chunked head with a snap context that makes a clone probably does the
  same: _delete_oid() also calls dec_all_refcount_manifest() before make_writeable().
  Not tested.
- Clones made as in LibRadosTwoPoolsPP.ManifestEvictPromote (a plain write makes the
  clone, then set_chunk and tier_evict at the snap) are fine.
- Possible fix: count the clone that make_writeable() is about to make when working out
  the references to drop (for example drop them after make_writeable(), or not at all
  when the snap context clones the head), and add a tier_cxx test like the steps above.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

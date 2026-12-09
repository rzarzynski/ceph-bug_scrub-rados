> This is @jhoblitt's AI agent.

h2. Summary

A librados client that seeks an object listing (@rados_nobjects_list_seek@, @rados_nobjects_list_seek_cursor@, or the
C++ @NObjectIterator::seek@) after the listing's pool has been deleted is killed by a failed assertion,
@FAILED ceph_assert(p != pools.end())@ in @OSDMap::raw_pg_to_pg@, instead of getting an error. The same listing
without the seek gets @-ENOENT@ from @rados_nobjects_list_next@. @rados_nobjects_list_get_cursor@ on a listing that
still holds fetched entries dereferences a null pool pointer in the same situation (SIGSEGV).

h2. Mechanism

Both @Objecter::list_nobjects_seek@ overloads map the new position to a placement group with
@osdmap->raw_pg_to_pg(pg_t(..., list_context->pool_id))@ without checking that the pool is still in the client's OSD
map ("Objecter.cc:4281":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.cc#L4281, "Objecter.cc:4294":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.cc#L4294, main 203e7c52025d). @OSDMap::raw_pg_to_pg@ asserts that it is
("OSDMap.h:1280-1283":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osd/OSDMap.h#L1280-L1283). @Objecter::list_nobjects_get_cursor@ calls
@osdmap->get_pg_pool(list_context->pool_id)->hash_key(...)@ for the first buffered entry ("Objecter.cc:4309":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.cc#L4309); @get_pg_pool@
returns null for a pool that is gone.

The fetch path already handles this: @Objecter::list_nobjects@ looks the pool up and completes the listing with
@-ENOENT@ when it is gone ("Objecter.cc:4325-4330":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/osdc/Objecter.cc#L4325-L4330). Opening a listing asks the cluster nothing, so a listing (or a
cached I/O context) opened before the deletion reaches the seek with a pool id the client's map no longer has.

The same code is at v19.2.7 ("Objecter.cc:3769":https://github.com/ceph/ceph/blob/9ec952b9f9668e9fa97e29a4c2b51e951674df2a/src/osdc/Objecter.cc#L3769, "Objecter.cc:3782":https://github.com/ceph/ceph/blob/9ec952b9f9668e9fa97e29a4c2b51e951674df2a/src/osdc/Objecter.cc#L3782, "Objecter.cc:3797":https://github.com/ceph/ceph/blob/9ec952b9f9668e9fa97e29a4c2b51e951674df2a/src/osdc/Objecter.cc#L3797), v20.2.4 ("Objecter.cc:3942":https://github.com/ceph/ceph/blob/7f793731f1b39eb4f465e960113d2363c311b964/src/osdc/Objecter.cc#L3942,
"Objecter.cc:3955":https://github.com/ceph/ceph/blob/7f793731f1b39eb4f465e960113d2363c311b964/src/osdc/Objecter.cc#L3955, "Objecter.cc:3970":https://github.com/ceph/ceph/blob/7f793731f1b39eb4f465e960113d2363c311b964/src/osdc/Objecter.cc#L3970; the assertion is "OSDMap.h:1466":https://github.com/ceph/ceph/blob/7f793731f1b39eb4f465e960113d2363c311b964/src/osd/OSDMap.h#L1466, the line the reproduction printed) and v21.1.2
("Objecter.cc:4125":https://github.com/ceph/ceph/blob/b6f98ed07f44274e393138ffbae442b7a3f7ec84/src/osdc/Objecter.cc#L4125, "Objecter.cc:4138":https://github.com/ceph/ceph/blob/b6f98ed07f44274e393138ffbae442b7a3f7ec84/src/osdc/Objecter.cc#L4138, "Objecter.cc:4153":https://github.com/ceph/ceph/blob/b6f98ed07f44274e393138ffbae442b7a3f7ec84/src/osdc/Objecter.cc#L4153).

radosgw's @rgw_list_pool@ resumes its listings with @nobjects_begin(cursor)@, which seeks through
@rados_nobjects_list_seek_cursor@ ("rgw_tools.cc:375":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/rgw/driver/rados/rgw_tools.cc#L375); we did not exercise that path.

h2. Affected versions

Verified in source at v19.2.7, v20.2.4, v21.1.2 and main (203e7c52025d); reproduced with the v20.2.4 librados client.

h2. Reproduction

The attached @repro.py@ calls the librados C API through Python @ctypes@ and is run where @librados.so.2@ and a
client keyring are available (we ran it in the Rook toolbox pod). For each scenario, in its own child process, it
creates an 8-PG pool, writes four objects, opens an I/O context and two listings, reads one entry from the second
listing and takes its cursor. It then removes the pool with @ceph osd pool rm@ from another process and calls
@rados_wait_for_latest_osdmap@, so the client has the map without the pool. With the pool kept, next, seek,
seek_cursor and get_cursor all return normally; after the deletion, a listing that only calls next gets @-2@ and the
process exits normally, while @rados_nobjects_list_seek@ and @rados_nobjects_list_seek_cursor@ each abort the process
on the assertion, and @rados_nobjects_list_get_cursor@ ends it with SIGSEGV.

Reproduced on a disposable single-zone cluster (rooket, Rook v1.21.1, radosgw 20.2.4). Verdict: v20.2.4 (7f793731f1b3), librados2 20.2.4 in the Rook toolbox pod: after `ceph osd pool rm` from another process and rados_wait_for_latest_osdmap, rados_nobjects_list_seek and rados_nobjects_list_seek_cursor on a listing of the deleted pool each killed the client with SIGABRT (OSDMap.h:1466 FAILED ceph_assert(p != pools.end()), backtrace through rados_nobjects_list_seek / _seek_cursor), and rados_nobjects_list_get_cursor on a listing still holding fetched entries with SIGSEGV; controls: the same calls with the pool kept exit 0, and a listing that only calls next after the deletion gets rc -2 (ENOENT) and exits 0 (Rook v1.21.1, 2026-10-31, rgw-file-r08).

The attached @repro.py@ (endpoint and credentials as parameters; exit 0 = reproduced) produced the attached @repro-output.txt@. Key lines:

<pre>
# librados listing seek after pool deletion — decisive run, 2026-10-31T07:54:13Z
# cluster: rooket rgw-file-r08 (kind, 1 worker, 1 OSD), Rook v1.21.1; client = the Rook toolbox pod (librados2-20.2.4-0.el9, python3 3.9, client.admin)
# image: quay.io/ceph/ceph:v20.2.4 = quay.io/ceph/ceph@sha256:6bb1c8a42fbc0bf87938946990b65174466997bc11c31eb5a323225a779fd8f9
# ceph versions: all 4 daemons ceph version 20.2.4 (7f793731f1b39eb4f465e960113d2363c311b964) tentacle (stable - RelWithDebInfo)
# command (in the toolbox pod): python3 repro.py --pool lsdel3
=== pool-kept: control: the pool is not deleted; next, seek and seek_cursor on the same listings
     a listing that has fetched once returned obj-3 (rc 0); a second listing is opened and not used yet
     rados_nobjects_list_next on the unused listing -> rc 0 entry obj-3
     rados_nobjects_list_next on the fetched listing -> rc 0 entry obj-0
     calling rados_nobjects_list_seek(listing, 0x10) ...
     rados_nobjects_list_seek returned 16
     calling rados_nobjects_list_seek_cursor(listing, cursor taken after the first entry) ...
     rados_nobjects_list_seek_cursor returned 0
     calling rados_nobjects_list_get_cursor(fetched listing, which still holds fetched entries) ...
     rados_nobjects_list_get_cursor returned a cursor
     the process continues normally
     -> process exit status 0
=== no-seek: control: pool deleted, then rados_nobjects_list_next only (no seek)
     a listing that has fetched once returned obj-3 (rc 0); a second listing is opened and not used yet
     rados_wait_for_latest_osdmap -> 0 (this client now has the map without the pool)
     rados_nobjects_list_next on the unused listing -> rc -2 entry None
     rados_nobjects_list_next on the fetched listing -> rc 0 entry obj-0
     the process continues normally
     -> process exit status 0
=== seek: pool deleted, then rados_nobjects_list_seek
     a listing that has fetched once returned obj-3 (rc 0); a second listing is opened and not used yet
     rados_wait_for_latest_osdmap -> 0 (this client now has the map without the pool)
     calling rados_nobjects_list_seek(listing, 0x10) ...
     stderr: /ceph/rpmbuild/BUILD/ceph-20.2.4/src/osd/OSDMap.h: In function 'pg_t OSDMap::raw_pg_to_pg(pg_t) const' thread 7f4543009e00 time 2026-10-31T07:54:25.753288+0000
     stderr: /ceph/rpmbuild/BUILD/ceph-20.2.4/src/osd/OSDMap.h: 1466: FAILED ceph_assert(p != pools.end())
     stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x12f) [0x7f45420cdf76]
     stderr: 2: /usr/lib64/ceph/libceph-common.so.2(+0x228111) [0x7f4542160111]
     stderr: 3: rados_nobjects_list_seek()
     -> process killed by signal 6 (SIGABRT)
=== seek-cursor: pool deleted, then rados_nobjects_list_seek_cursor (the seek radosgw's pool listing uses)
     a listing that has fetched once returned obj-3 (rc 0); a second listing is opened and not used yet
     rados_wait_for_latest_osdmap -> 0 (this client now has the map without the pool)
     calling rados_nobjects_list_seek_cursor(listing, cursor taken after the first entry) ...
     stderr: /ceph/rpmbuild/BUILD/ceph-20.2.4/src/osd/OSDMap.h: In function 'pg_t OSDMap::raw_pg_to_pg(pg_t) const' thread 7f099bccae00 time 2026-10-31T07:54:29.878872+0000
     stderr: /ceph/rpmbuild/BUILD/ceph-20.2.4/src/osd/OSDMap.h: 1466: FAILED ceph_assert(p != pools.end())
     stderr: 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x12f) [0x7f099ad8ef76]
     stderr: 2: /usr/lib64/ceph/libceph-common.so.2(+0x227f4f) [0x7f099ae20f4f]
     stderr: 3: rados_nobjects_list_seek_cursor()
     -> process killed by signal 6 (SIGABRT)
=== get-cursor: pool deleted, then rados_nobjects_list_get_cursor on a listing holding fetched entries
     a listing that has fetched once returned obj-3 (rc 0); a second listing is opened and not used yet
     rados_wait_for_latest_osdmap -> 0 (this client now has the map without the pool)
     calling rados_nobjects_list_get_cursor(fetched listing, which still holds fetched entries) ...
     -> process killed by signal 11 (SIGSEGV)
=== summary
pool-kept    exit=0 ceph_assert=no
no-seek      exit=0 ceph_assert=no
seek         exit=-6 ceph_assert=yes
seek-cursor  exit=-6 ceph_assert=yes
get-cursor   exit=-11 ceph_assert=no
REPRODUCED: a listing seek after its pool is deleted aborts the client process; without the seek the listing returns an error
also: rados_nobjects_list_get_cursor after the deletion killed the process (signal 11)
exit=0
</pre>

h2. Suggested fix

Look the pool up with @get_pg_pool()@ in the two seek overloads and in @list_nobjects_get_cursor@, and when it is gone
leave the listing's placement group as it is (and return the stored position as the cursor), so that the next
@list_nobjects()@ completes with @-ENOENT@ as it already does for a listing that did not seek. See the attached
@fix.patch@ (against main 203e7c52025d, not compiled):

<pre>
-  pg_t actual = osdmap->raw_pg_to_pg(pg_t(pos, list_context->pool_id));
-  list_context->current_pg = actual.ps();
+  // the pool may have been deleted since the listing was opened; the next
+  // list_nobjects() then completes with -ENOENT
+  if (const pg_pool_t *pool = osdmap->get_pg_pool(list_context->pool_id); pool) {
+    list_context->current_pg = pool->raw_pg_to_pg(pg_t(pos, list_context->pool_id)).ps();
+  }
</pre>

No pull request is opened. The patch is offered here for a maintainer to take.

h2. Prior art

Tracker searches across all projects, in subjects and descriptions, for @raw_pg_to_pg@, @list_nobjects_seek@,
@nobjects_list_seek@ and @pools.end()@ found no report of this. Related but different:
"#20632":https://tracker.ceph.com/issues/20632 (the same assertion text during a hammer to jewel upgrade, closed Won't
Fix) and "#51846":https://tracker.ceph.com/issues/51846 (a @LibRadosList@ cursor test that did not complete). GitHub
PR searches in ceph/ceph for @list_nobjects_seek@, @raw_pg_to_pg@, @nobjects_list_seek@, @list_nobjects@,
@nlist_seek@ and @seek_cursor@ found no change to these lines; the closest is
"#6639":https://github.com/ceph/ceph/pull/6639 (merged 2019, a null-pointer check in the listing functions, not in the
seek). Each search was checked against a query with a known match (@raw_pg_to_pg@ finds
"#20632":https://tracker.ceph.com/issues/20632 and PR "#63873":https://github.com/ceph/ceph/pull/63873).

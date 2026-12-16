h3. Summary

On EC pools with @allow_ec_optimizations@, an OSD with @osd_ec_partial_reads = false@ aborts on a client read of an object whose last stripe ends in chunk 0, short of that chunk's last page (with a 16 KiB chunk, a tail of at most 12 KiB):

<pre>
src/common/interval_map.h:177 : In function 'void interval_map<...>::insert(K, K, V&&)', ceph_assert(len == s.length(v))
</pre>

With that shard missing, it aborts in the decode instead: @ECCommon.cc ClientReadCompleter::finish_single_request() ceph_assert(r == 0)@.

h3. Cause

With the option off, @ECBackend::objects_read_async()@ (src/osd/ECBackend.cc:1370 on main) rounds each read up to whole stripes, which can run past the end of the object. The read pipeline stops the shard reads and the zero padding for decode at the end of the object, so it holds less than it was asked to return.

Fast EC was never intended to work with partial reads disabled: the option is there to turn off partial reads on legacy EC pools. It is set per OSD, not per pool, so turning it off for legacy pools also affects every Fast EC pool on those OSDs.

h3. Reproducer

3 classic OSDs with @osd_ec_partial_reads = false@ and a k=2 m=1 pool with @stripe_unit=16384@ and @allow_ec_optimizations@: write and read back 16 objects of 9306 bytes. On main (c3642111597) two OSDs abort.

h3. Affected

main, umbrella and tentacle, which have the same rounding code. The crimson OSD rounded every read this way, without the option: https://tracker.ceph.com/issues/84449.

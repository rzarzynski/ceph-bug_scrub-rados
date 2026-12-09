The consistency checker in ceph_test_rados_io_sequence (PR #62170) tells
the primary OSD to return the parity chunks with the next read of an
object (`injectparityread`). On a pool without allow_ec_optimizations,
the legacy read path builds this reply in
ECCommonL::ReadPipeline::create_parity_read_buffer(). This function
removes the parity chunks from the decode input before it decodes the
data chunks. If a data shard is missing, the decode gets fewer than k
chunks, and the primary asserts:

<pre>
../src/osd/ECUtilL.cc: 58: FAILED ceph_assert(r == 0)
 2: (ECLegacy::ECCommonL::ReadPipeline::create_parity_read_buffer(...))
 3: (ECLegacy::ClientReadCompleter::finish_single_request(...))
 4: (ECLegacy::ECCommonL::ReadPipeline::complete_read_op(ECLegacy::ECCommonL::ReadOp&))
 5: (ECLegacy::ECBackendL::handle_sub_read_reply(pg_shard_t, ECSubReadReply&, ZTracer::Trace const&))
 6: (ECLegacy::ECBackendL::_handle_message(boost::intrusive_ptr<OpRequest>))
 7: (ECSwitch::_handle_message(boost::intrusive_ptr<OpRequest>))
</pre>

With debug_osd 20, the log line before the assert shows one chunk for
two wanted data shards:

<pre>
create_parity_read_buffer going to decode:  wanted_to_read=0,1 to_decode={0=buffer::list(len=32768, ...
</pre>

If the parity shard is missing instead, create_parity_read_buffer()
appends an empty buffer for it. The read returns the data without the
parity. The checker then fails with "Generated parity did not match read
in parity shards", but the data on disk is good.

The optimized path does not have this problem. Its
ClientReadCompleter::finish_single_request() in ECCommon.cc decodes the
missing buffers first, and then builds the reply.

Only test clusters can hit this, because the inject needs
bluestore_debug_inject_read_err. But it stops chaos runs. vstart_chaos
(PR #72412) sets this option and runs ceph_test_rados_io_sequence on
legacy EC pools. On a 2+1 legacy pool, three of six 1-hour runs stopped
on this bug: two on the assert, after 9 and 10 minutes, and one on the
false parity mismatch.

h3. Reproducer

This reproducer is deterministic. We ran it on main at aaba23a5043, in a
build directory:

<pre>
MON=1 MGR=1 OSD=3 MDS=0 RGW=0 ../src/vstart.sh -n -o 'bluestore_debug_inject_read_err = true' -o 'debug_osd = 20'
ceph osd erasure-code-profile set ecl k=2 m=1 crush-failure-domain=osd
ceph osd pool create ecl 8 8 erasure ecl
ceph osd pool set ecl allow_ec_optimizations false
ceph osd pool set ecl min_size 2
head -c 65536 /dev/urandom > obj1.in
rados -p ecl put obj1 obj1.in
ceph osd map ecl obj1
# acting [P,D,Q]: P is the primary, D holds data shard 1, Q holds the parity
# kill osd.D, then:
ceph osd down osd.D
ceph tell osd.P injectparityread ecl obj1
rados -p ecl get obj1 obj1.out
</pre>

Results:

* No OSD down: the read returns 98304 bytes (64 KiB of data and 32 KiB of parity).
* osd.Q down: the read returns 65536 bytes, without the parity.
* osd.D down: osd.P asserts at ECUtilL.cc:58, and the read does not complete.

h3. Fix sketch

In create_parity_read_buffer(), decode with all the chunks that were
read, parity included, and ask the decode for every data and parity
shard. Then build the reply from the data chunks in order, followed by
the parity chunks. The erasure code plugins can rebuild a missing parity
chunk in the same decode. Another option: if a shard is missing, ignore
the inject and return only the data.

Affected versions: main, v21.x (v20.2.0 does not have the inject)

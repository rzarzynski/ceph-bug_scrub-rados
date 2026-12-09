<pre>
In https://github.com/ceph/ceph/pull/72643 (pools over zones), a split read with OPERATION_LOCALIZE_READS reads its
data from shards in the client's zone, and once require_osd_release is past umbrella it takes the internal version
from the shards it reads (InternalVersionStrategy::FromParticipatingShards). But SplitOp::init_read() still sets
primary_required when the caller asks for the object's version (orig_op->objver), and librados asks for it on every
read unless the IoCtx has set_no_version_on_read(true) (IoCtxImpl::operate_read passes get_objver_for_read()). So
each such read also sends the reference sub-read to the primary, which for a pool over zones is in the other zone for
about half the PGs: one cross-zone round trip per read.

Seen when LibRadosSplitOpZoneStats.LocalizeReadsStaysInZone1/3 and Zone1MultiChunkDataSubReadsStayInZone1/3
(src/test/librados/split_op_cxx.cc) expect no sub-read in the other zone: one per read went there, in both jobs of
https://pulpito.ceph.com/aainscow-2026-11-10_08:48:40-rados:singleton-wip-aainscow-stretch-qa-261109i-distro-default-smithi/

Possible fix: under FromParticipatingShards, return the object's version from the participating shards, as the
internal version already is, so a plain read needs the primary only for non-read ops; the two tests then expect
no sub-read in the other zone. To check first: with FastEC, a data shard that the latest partial write skipped
keeps an older object_info, so its user version may be stale; the version may have to come from a shard in the
client's zone that every write updates.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

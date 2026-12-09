An OSD that is primary for a legacy (non-optimized) EC pool can fail

<pre>
PrimaryLogPG.cc: FAILED ceph_assert(recovering.count(soid))
in PrimaryLogPG::on_failed_pull()
from ECBackendL::RecoveryBackend::continue_recovery_op()
from ECBackendL::RecoveryBackend::run_recovery_op()
from PrimaryLogPG::recover_replicas()
from OSD::do_recovery()
</pre>

when it pushes an object to another shard and cannot get a valid hinfo for its own shard: @hinfo_key@ is missing or does not decode, or its total chunk size does not match the shard size. It was seen on squid 19.2.1 after ceph-objectstore-tool removed an object attribute on the primary's shard.

Cause: in @continue_recovery_op()@'s inconsistent-hinfo branch, @op@ is a reference to the @recovery_ops@ entry. The code erases that entry and then passes @op.hoid@ to @on_failed_pull()@, which reads freed memory. If the object name is longer than 15 characters, @std::string@ keeps it in a separate heap buffer, which the allocator has already overwritten. The lookup in @PrimaryLogPG::recovering@ then misses and the assert fires. Rados bench names are about 45 characters. Shorter names usually survive in the freed map node, so for them the bug is silent.

Reproducer: @qa/standalone/erasure-code/test-erasure-recovery-bad-hinfo.sh@ (in the fix PR). It writes an object while one shard is down, runs @rm-attr hinfo_key@ on the primary's shard, and brings the shard back. On main e94189ae1d7 it fails with the assert. With the fix, the primary marks its own shard missing, rebuilds the object from the other shards and the PG goes clean.

Affected: main and tentacle (@src/osd/ECBackendL.cc@) and squid (@src/osd/ECBackend.cc@). Pools with @allow_ec_optimizations@ do not have this path.

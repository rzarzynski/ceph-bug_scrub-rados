h3. Summary

@ceph osd pool set <pool> fingerprint_algorithm none@ is rejected, while setting @fingerprint_algorithm@ to an arbitrary string succeeds and stores it in the pool. @dedup_chunk_algorithm@ behaves the same way.

h3. Steps to reproduce

<pre>
$ ceph osd pool create test
$ ceph osd pool set test fingerprint_algorithm none
Error EINVAL: unrecognized fingerprint_algorithm 'none'
$ ceph osd pool set test fingerprint_algorithm foo
set pool 1 fingerprint_algorithm to foo

$ ceph osd pool set test dedup_chunk_algorithm none
Error EINVAL: unrecognized fingerprint_algorithm 'none'
$ ceph osd pool set test dedup_chunk_algorithm foo
set pool 1 dedup_chunk_algorithm to foo
</pre>

The error for @dedup_chunk_algorithm@ also names the wrong option ("unrecognized fingerprint_algorithm").

h3. Root cause

@pg_pool_t::get_fingerprint_from_str()@ and @pg_pool_t::get_dedup_chunk_algorithm_from_str()@ return 0 (@TYPE_FINGERPRINT_NONE@ / @TYPE_DEDUP_CHUNK_NONE@) for "none", and -1 for an unknown value. @OSDMonitor::prepare_command_pool_set()@ checks the result with @if (!alg)@, so the check is inverted: "none" is rejected and every unknown value is accepted.

h3. Impact

* "none" cannot be set explicitly; only @unset@ clears the option.
* An invalid value is stored in the pool. @pg_pool_t::get_fingerprint_type()@ then returns -1, which @PrimaryLogPG::get_fpoid_from_chunk()@ does not treat as @TYPE_FINGERPRINT_NONE@, so it reaches the @default:@ branch of its switch, which is @assert(0)@.

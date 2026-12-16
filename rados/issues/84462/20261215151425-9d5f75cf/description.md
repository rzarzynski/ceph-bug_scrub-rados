@PaxosService::trim()@ runs from @Monitor::tick()@ while holding @Monitor::lock@. For every version it trims, it calls @MonitorDBStore::exists("full_<v>")@ before erasing that key. Each @exists()@ call is a rocksdb iterator seek.

With full-map pruning (@mon_osdmap_full_prune_*@), most @full_<v>@ keys in the trimmed range have already been deleted. So each seek walks over tombstones and ends up reading and checksumming the data block of the next live key, which is usually a pinned full map (~1 MB here) further along.

Normally only a few hundred epochs are trimmed at a time and this cost doesn't show. But something can hold osdmap trimming back for a while, such as a down OSD, PGs that aren't clean, or @min_last_epoch_clean@ not advancing. When that hold is released, @maybe_trim()@ trims @paxos_service_trim_max@ x @paxos_service_trim_max_multiplier@ versions (500 x 20 = 10,000) in one go. That trim takes longer than the election timeout (@mon_lease@ x @mon_lease_ack_timeout_factor@, 10 s by default), and then:

# The leader freezes inside @trim()@. Every mon command and every paxos round on that mon blocks.
# The peons hit the lease timeout and call an election.
# With the classic strategy, the frozen leader comes back and wins again, then redoes the trim from the start. This takes ~5 s the second time because the blocks are now cached.
# The cluster spends 30-35 s without a stable quorum.

Every mon applies the same trims, so every mon's store is in the same state. Electing a different leader only moves the trim, and the freeze, to that mon.

h3. Stack of the frozen thread

eu-stack samples of the leader; all 7 of the 12 samples that fell inside a freeze show:

<pre>
Monitor::tick
 PaxosService::maybe_trim
  PaxosService::trim
   MonitorDBStore::exists("osdmap", "full_<v>")
    rocksdb::DBIter::Seek (FindNextUserEntry)
     BlockFetcher::ReadBlock -> pread / XXH3 block checksum
</pre>

h3. Reproduction

vstart, built from main (e01800dee05), Debug build:

# Start a 5-mon vstart cluster with 3 real OSDs, classic election strategy, and default paxos, lease and trim settings (@paxos_service_trim_max=500@, @paxos_service_trim_max_multiplier=20@, @mon_compact_on_trim=true@, @mon_lease=5@). Use @debug_mon=10@.
# Grow the osdmap to production size. Add ~7,100 fake OSDs with @ceph osd create <uuid>@; they never boot. Load a CRUSH map that places them under a separate root, using one @setcrushmap@. The full osdmap is then ~1 MB.
# Create a replicated pool (size 3, min_size 1) on the 3 real OSDs, write some data, and set @noautoscale@ (see notes).
# Block osdmap trimming: @ceph osd set noout@, stop one real OSD, then @ceph osd down@ it.
# Generate osdmap epochs by toggling OSDMap flags in a loop until ~25,000 epochs are retained.
# Make sure the mon stores are cold in page cache. We restored them from a snapshot before each run.
# Start ~1 osdmap change/s of background load. Poll each mon's asok @mon_status@ every second with a 3 s timeout; it takes @Monitor::lock@. Then start the stopped OSD and @ceph osd unset noout@.
# The first trim is 10,000 epochs. Watch for @mon_status@ timeouts on the leader, @calling monitor election@ in the peons' logs, and the time from the @trim from@ log line to the next @encode_trim_extra@ line on the trimming thread (@maybe_trim()@ logs that right after @trim()@ returns).

Note: with the pg_autoscaler on, it merged the pool from 128 to 32 PGs after the OSD came back. In one run, @min_last_epoch_clean@ then stayed at 15 and trim never started in 45 minutes. Setting @noautoscale@ avoids this.

h3. Results

5-mon vstart, ~7,100 OSDs, ~25,000 retained epochs. Unpatched main:

|_. run |_. time in first @trim()@ (10,000 epochs) |_. redone 10,000 trim |_. longest @mon_status@ freeze |_. time without stable quorum |
| 1 | 24.2 s | 4.9 s | 23 s | 30 s |
| 2 | 24.7 s | 5.1 s | 23 s | 35 s |
| 3 | 23.1 s | - | 23 s | 33 s |
| 4 | 22.7 s | 5.2 s | 23 s | 32 s |

After the redone trim, the next steps (7,700 / 3,860 / 1,930 epochs) still spent 1.0-3.8 s each in @trim()@.

h3. Proposed fix

The @exists()@ check isn't needed for correctness, because erasing a key that doesn't exist is a no-op. Erase @full_<v>@ unconditionally, the same way the plain @<v>@ keys are already erased.

With that change on main, the same first trim spends 0.008-0.017 s in @trim()@ (3 runs with a saved trim window). There were no @mon_status@ freezes and no elections in any of the 4 patched runs. The cost is one extra erase op per trimmed version, plus a tombstone for each @full_<v>@ that didn't exist. Compaction drops those along with the @<v>@ tombstones. PR to follow.

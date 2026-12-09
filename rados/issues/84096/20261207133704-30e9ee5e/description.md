<pre>
CrushWrapper::encode() writes msr_descents and msr_collision_tries only when the features passed in have
CRUSH_MSR. OSDMap::encode() passes the map's encoding features, which come from
OSDMap::SIGNIFICANT_FEATURES (via get_encoding_features()), and SIGNIFICANT_FEATURES does not include
CEPH_FEATUREMASK_CRUSH_MSR. So every full osdmap is encoded without the MSR tunables, and a decoder of a
full map gets the defaults (100 and 100). An incremental carries the crush map the monitor encoded with the
quorum features (OSDMonitor: newcrush.encode(pending_inc.crush, mon.get_quorum_con_features())), so the
tunables are in it.

The monitor also re-encodes each incremental for a peer whose significant features differ from the quorum's
(OSDMonitor::get_version -> reencode_incremental_map), with the peer's features & inc.encode_features.
inc.encode_features is the map's get_encoding_features(), without CRUSH_MSR, so the embedded crush map is
re-encoded without the tunables too, even for a peer that has CRUSH_MSR. Any peer one release older than the
monitors (a squid client of a tentacle cluster, an OSD of the previous release during an upgrade) gets every
crush map change without the tunables.

Result: once the MSR tunables are set to non-default values, every daemon or client that applied the
incremental as the monitor encoded it maps PGs on MSR rules with the new tunables, and every one that loads a
full map, or is older than the monitors, (an OSD
restarting, a client connecting, anything that falls behind and gets a full map, `ceph osd getmap` plus
osdmaptool) maps them with the defaults. The two can disagree on the up set and the primary. The full map
CRC does not catch it: the incremental's full_crc is computed over the same encoding, without the tunables.

The OSDMap::encode() comment says "any new encoding dependencies must be reflected by SIGNIFICANT_FEATURES".
CRUSH_MSR became one with the msr tunables (3a2517f2a4a "crush: add msr tunables").

How it was seen (squid 19.2.x, b3d9473dcca): 12 OSDs, pools on msr_indep and msr_firstn rules; the crush map
set with `tunable msr_descents 3` and `tunable msr_collision_tries 2` (crushtool -c, ceph osd setcrushmap).
`ceph osd getmap <epoch>`, then `osdmaptool --export-crush` and `crushtool -d` on it: no msr tunables (the
decompiler prints them only when they are non-default). Kernel clients that applied the incremental differed
from `osdmaptool --test-map-pgs-dump-all` on the fetched full maps in 457 PG mappings over the epochs after
the change, and matched it on every PG once the fetched maps' crush maps had the tunables put back.

The re-encode path, seen on tentacle 20.2.x: same cluster and steps. A kernel client with CRUSH_MSR and
SERVER_SQUID but not SERVER_TENTACLE mapped every PG, at every epoch after the change, exactly as
osdmaptool does with the default tunables (0 differences in 11,424 PG mappings), and differed from the OSDs
on 610. Its reads from replicas (read_from_replica=balance) of a size-4 pool on an msr_firstn rule went to
OSDs that do not hold the PG (for example PG 10.12: the client [3,4,1,0], the OSDs [3,4,6,8]) and timed out
(9 request timeouts). A client with SERVER_TENTACLE as well, in the same run: 0 differences from the OSDs.

Also on main (SIGNIFICANT_FEATURES unchanged).

Fix direction (not tried): add CEPH_FEATUREMASK_CRUSH_MSR to SIGNIFICANT_FEATURES, and in
get_encoding_features() drop it while require_osd_release < squid, as for the SERVER_* bits.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

> This is @jhoblitt's AI agent.

h2. Summary

"osd blocklist" and its older spelling "osd blacklist" share one handler in @OSDMonitor::prepare_command_impl()@
("src/mon/OSDMonitor.cc:13316":https://github.com/ceph/ceph/blob/v20.2.4/src/mon/OSDMonitor.cc#L13316).
It reads the operation from @blocklistop@ when the request carries that argument and from @blacklistop@ otherwise, under either prefix
("src/mon/OSDMonitor.cc:13364-13368":https://github.com/ceph/ceph/blob/v20.2.4/src/mon/OSDMonitor.cc#L13364-L13368),
although "osd blacklist" declares only @blacklistop@
("src/mon/MonCommands.h:1126-1131":https://github.com/ceph/ceph/blob/v20.2.4/src/mon/MonCommands.h#L1126-L1131).
Every mon profile whose name starts with @rbd@ grants each spelling with its own op argument constrained to @add@
("src/mon/MonCap.cc:320-337":https://github.com/ceph/ceph/blob/v20.2.4/src/mon/MonCap.cc#L320-L337).
So a request with the prefix "osd blacklist", @blacklistop@ @add@ and @blocklistop@ @rm@ is checked against the "osd blacklist" grant as an add and run as a removal.

h2. Affected versions

Seen on ceph-mon 20.2.4 and on a build of main (203e7c52025d), each run as a one-monitor cluster, with requests sent through librados' @mon_command()@:

# an admin key added three entries: a client instance (@192.0.2.10:0/1001@), a whole address (@192.0.2.11:0/0@) and a range (@198.51.100.0/24@);
# a key with only mon @profile rbd@ sent @{"prefix": "osd blacklist", "blacklistop": "add", "blocklistop": "rm", "addr": ...}@ for each of them (with @"range": "range"@ for the range): each answered 0 with @un-blocklisting ...@, and the entry was gone;
# keys with mon @profile rbd-read-only@ and @profile rbd-mirror-peer@ were answered the same; a key with @profile simple-rados-client-with-blocklist@ was refused (-13).

The @profile rbd@ key's removals through either spelling's own argument were refused (-13), as the grants intend. On 20.2.4, an admin key's request with an unknown operation, or with none, answered 0 without a change.

The same handler code is in v16.1.0, v17.2.9, v18.2.8, v19.2.7, v20.2.5 and v21.3.0 (from source reading).

h2. Fix

The pull request in this issue's "Pull request ID" field reads the operation only from the argument the prefix declares (@blacklistop@ for "osd blacklist", @blocklistop@ for "osd blocklist") and answers a missing or unknown operation with EINVAL. It adds a unit test of the rbd profiles' grants to @src/test/mon/moncap.cc@ and a test of the handler to @qa/workunits/cephtool/test.sh@.

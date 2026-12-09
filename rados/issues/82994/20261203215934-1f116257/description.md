<pre>
The Objecter and the CephContext both observe crush_location. On a change, the CephContext's observer parses
the option into cct->crush_location, and Objecter::handle_conf_change() copies cct->crush_location
(Objecter::update_crush_location()). But the config proxy calls the observers of a change in the order of their
addresses (ObserverMgr's rev_obs_map is a std::map keyed by the observer pointer), not the order in which they
were added. When the Objecter's observer runs first, it copies the previous location. The order is fixed for the
life of the process, so such a client stays one change behind: its localized reads go to the OSDs of its
previous location.

Seen in the librados split-read zone tests of https://github.com/ceph/ceph/pull/72643 (pools over zones, not
merged yet), which move their client between zones with conf_set("crush_location"): four
LibRadosSplitOpZoneStats tests failed, every count matching a client one zone behind, in 1 of 5
rados/singleton rados-api-zones jobs:
https://pulpito.ceph.com/aainscow-2026-11-10_08:50:10-rados:singleton-wip-aainscow-stretch-qa-261109i-distro-default-smithi/739833/
The same code is on main.

Fix: parse the option in the Objecter's own observer before copying it. A unit test calls
Objecter::handle_conf_change() after a crush_location change that the CephContext's observer has not seen; it
fails without the fix (the Objecter keeps the old location) and passes with it.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

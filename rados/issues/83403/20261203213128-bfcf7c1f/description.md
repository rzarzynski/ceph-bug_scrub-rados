<pre>
Under cephadm, the daemon watchdog counts an OSD that the OSD thrasher
stopped as a failed daemon. When the thrasher's random actions leave that
OSD down for more than daemon_timeout (300 seconds), the watchdog stops
every daemon and the job fails.

This ended 3 of 21 upgrade/umbrella-x stress-split jobs on 2026-11-20, on
Rocky 10 with podman and on Ubuntu 24.04 with docker:

  774941  osd.0 down for 303 s
          https://pulpito.ceph.com/aainscow-2026-11-20_07:55:50-upgrade:umbrella-x:stress-split-wip-aainscow-poolmig-bit54-qa2-261119-distro-default-smithi/774941/
  775655  osd.0 down for 302 s
          https://pulpito.ceph.com/aainscow-2026-11-20_16:51:43-upgrade:umbrella-x-wip-aainscow-stretch-fixpack-261120-distro-default-smithi/775655/
  775662  osd.2 down for 301 s
          https://pulpito.ceph.com/aainscow-2026-11-20_16:51:43-upgrade:umbrella-x-wip-aainscow-stretch-fixpack-261120-distro-default-smithi/775662/

775662 failed with "The WatchDog barked due to Daemon ceph.osd.2 has
failed". In 774941 and 775655 the watchdog stopped the daemons while the
thrasher was reviving another OSD. That OSD then never reached a monitor,
so those jobs failed with "timed out waiting for admin_socket to appear
after osd.N restart". Each teuthology.log has lines like these (from
775655), a little over 300 seconds after the thrasher's "Killing osd N":

  daemon_watchdog:daemon ceph.osd.0 is failed for ~302s
  daemon_watchdog:BARK! unmounting mounts and killing all daemons

The OSDs stopped and started cleanly.

Cause: d0c4182bf57 (qa/suites/rbd/nvmeof: add multi-subsystem setup and
thrash test) changed the watchdog's check for a failed daemon from

  daemon.running() and daemon.proc.finished

to

  daemon.finished()

and dropped running(). For a daemon that teuthology runs itself
(DaemonState), finished() is false after stop(), so nothing changed for
those. For a cephadm unit (CephadmUnit), finished() means "systemctl
status fails", which is also true for a unit that was stopped on purpose;
running() is false then. Squid still has the old check. Tentacle and
umbrella have the new one.

Fix: check running() again (draft PR to follow).
</pre>

Raised by Claude Code (https://claude.com/claude-code).

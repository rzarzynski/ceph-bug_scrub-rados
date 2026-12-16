This is a slight variation of https://tracker.ceph.com/issues/66641

We have seen the following situation more than once:

* A user uses a CRUSH rule with OSD-level (not host-level) redundancy for an erasure-coded HDD pool (e.g., EC 8+3) where they want space savings not possible with host-based redundancy but accept the downtime during host reboots
* The user complains that their cluster is slow
* An external consultant tells the user that the slowness is due to the lack of NVMe-backed DB devices, not noticing the CRUSH rule with OSD-level failure domain, i.e., that the setup would be invalid
* The user runs "ceph-volume lvm migrate" or something equivalent to move the DB to NVMe

Result: OSDs are now sharing their DB device as LVM volumes on the NVMe, but nothing guarantees that the erasure-coded chunks do not end up on the same NVMe. I.e., the loss of a single NVMe would result in unrecoverable data loss, as too many EC chunks would be lost at once.

While the perfect solution would be the insertion of a new CRUSH bucket type ("shareddb" or something) between "host" and "osd", this is impossible.

Therefore, let's settle for the next best solution: if a pool exists where the CRUSH failure domain is OSD and shared DB devices exist, make it a health warning.

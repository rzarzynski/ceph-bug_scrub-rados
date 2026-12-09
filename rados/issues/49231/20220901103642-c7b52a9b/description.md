Version: 13.2.10 (564bdc4ae87418a232fc901524470e1a0f76d641) mimic (stable)

I'm repeatedly observing that the MONs become unresponsive over extended periods of time, for example, 70 minutes as reported here. I observed two 70-minutes instances during an 11-hour window recently, but have seen this problem for over a year now. Symptoms:

- the MONs use 100% CPU
- booting OSDs cannot join the cluster
- MONs don't respond to MGR and OSD beacons while still
  marking them out, leading to storage service down time
- for some reason, the MDS cluster is unaffected
- peering that starts does not complete; this can lead to stuck IO
- changes to the cluster map are not applied (not even detected/handled?)
- IO continues as long as nothing goes down (services running match last active cluster map)
- admin commands (ceph status etc.) are extremely slow

I'm not able to match this to client IO or reproduce this. The most significant indicator that shows up in our monitoring is an extremely increased network traffic on the MON servers; see packet reports attached.

Additional information:

- the outage starts on all MONs at the same time, but the MONs come back at different times
- the outage duration of each MON is roughly proportional to their number of client connections (open sessions)
- the MONs are in quorum the whole time
- mon_status does not show anything unusual, the states are: leader, peon, peon; all in quorum
- sometimes slow ops are reported for some MONs
- the combined MON cluster outage continues until the last MON gets back to normal, a single MON in this state drags everything down
- the incidents do not follow IO patterns, but seem to be more frequent under heavier load
- our MON DB is on RAID10 arrays of 6 high-performance SSDs, DB size currently 2GB (I just added a lot of OSDs and the cluster is re-balancing), usual size 150-400MB
- network is operating fine, 2x10G LACP bond on the MONs
- RAM usage of MONs is low and does not increase during incident
- we have a large number of snapshots on our RBD pools

I suspect that a MON-client sync might be the issue. I have observed something similar (but not the same) during synchronization of a freshly deployed MON. Here, the reason was stated to be a large number of snapshots. Setting `mon_sync_max_payload_size=4096` solved the issue.

I have currently no idea how to reproduce or debug this further. I have not found anything that allows to predict incidents. The logs contain nothing unusual as far as I can tell. As a half-working mitigation I set MGR and OSD beacon timeouts to 24h to avoid these services going down. I'm praying that we don't have a disk fail during these incidents.

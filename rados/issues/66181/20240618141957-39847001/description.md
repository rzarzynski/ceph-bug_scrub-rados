On version 18.2.0 clusters exhibit an issue that can be reproduced in this environment with the following steps:

- Create new OSDs on a new server with the config parameter osd_crush_initial_weight = 0. 
- Add CRUSH weight to the OSDs in question to trigger peering
- Some subset of PGs will go into stuck peering state. [Attached find a pg query during this stuck peering state]
- Changing the primary affinity (to == 0) of the OSD which was given weight induces more peering and this peering succeeds.

An alternative workaround process was found to not cause the peering issue. When adding OSDs with osd_crush_initial_weight = 0

- Iterate over new OSDs and set their primary affinity to 0 Iterate again and give them weight. Once all that peering completes iterate again setting their primary-affinity to 1. This peering succeeds with no issue.

Attached find logs of an impacted OSD with debug_ms = 1 and debug_osd = 20

The config parameter osd_crush_initial_weight = 0 is mentioned but I have no reason to believe the creation of an OSD without it would not cause the stuck peering issue as well.

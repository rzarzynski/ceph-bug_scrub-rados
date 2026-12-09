A 0-weight CRUSH rule when applied can result in a pool having no eligible OSDs consequently make the pool's data unavailable.

For eg in this case:
Existing RGW index pools were using HDD-based CRUSH rules.
A new CRUSH rule was created for the RGW index pool to use SSD OSDs.
New OSDs were added with a default CRUSH weight of 0.
The RGW index pool was changed from the HDD-based rule to the SSD-based rule.
Since the SSD OSDs had a CRUSH weight of 0, the pool had no eligible OSDs, resulting in data unavailability/outage.

Ask:
Ceph should warn users when a 0-weight CRUSH rule is in use and require explicit confirmation (with --yes-i-really-really-mean-it argument) before applying such a rule to a pool.

Scenario 1 - Warning when a 0-weight rule is already in use 
This covers the case where the situation has already happened  
i.e  A pool is already pointing to a CRUSH rule whose OSDs all have weight=0. Ceph should detect this and surface a warning in cluster health. 
ceph status  →  HEALTH_WARN  →  "pool 'rgw-index' crush rule 'ssd-rule' has no eligible OSDs (all weights are 0)" 

Scenario 2 - Warning + --yes-i-really-really-mean-it when applying a 0-weight rule 
This is the prevention side. Before the pool is changed, Ceph checks the new rule, detects all-zero weights, and blocks the command with an explicit warning.  
Block ceph osd pool set <pool> crush_rule <rule> with a descriptive error and require --yes-i-really-really-mean-it when the new rule has all-zero OSD weight.

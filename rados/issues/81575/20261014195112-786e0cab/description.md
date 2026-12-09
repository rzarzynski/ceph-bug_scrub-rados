In the current implementation, when a pool undergoes PG autoscaling, the balancer module does not add pg_upmap entries until the autoscale activity is complete and misplaced objects drop below the configured threshold (default 5%).

This leads to scenarios where:

# PGs are highly imbalanced across OSDs during autoscale (e.g., one OSD having <10 PGs while another has >90 PGs).
# Some OSDs quickly reach backfillfull/full thresholds while others remain underutilized, despite plenty of raw capacity available.
# Autoscaler cannot proceed further because pools are marked full, leading to issues (blocked backfill, HEALTH_ERR).

Proposal:

# Enhance the Balancer module so that pg_upmap entries can be applied proactively during PG autoscaling events. Specifically:
# Allow the Balancer to redistribute PGs even when autoscaling is in progress.
# Relax the misplaced-object threshold temporarily for balancing actions when the cluster is in a controlled autoscale state.
# Ensure that pg_upmap mappings are updated incrementally as new PGs are created, reducing the risk of individual OSDs from becoming full.

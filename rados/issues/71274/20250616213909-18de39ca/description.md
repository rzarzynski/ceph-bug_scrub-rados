Scenario:
  1.When the number of replicas is equal to the number of cluster nodes（The fault domain is host）
  2.The number of OSDs or crush weights of nodes are inconsistent

When the above conditions are met, the calc_pg_upmaps function may not be balanced

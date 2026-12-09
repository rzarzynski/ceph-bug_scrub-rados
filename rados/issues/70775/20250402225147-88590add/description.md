I propose to drop the mon_pg_warn_max_object_skew warning.
Currently, the warning is not show for pools with pg autoscale on.
From experience, when autoscale mode is off/warn, then the warning can trigger in some cases, but it is quickly disabled (mon_pg_warn_max_object_skew=0) because the cluster has some intentional skew.
In both cases, the warning is disabled -- so IMHO we should just drop this to avoid confusing non-expert users.

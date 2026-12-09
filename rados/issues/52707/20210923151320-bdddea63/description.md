In telemetry reports there are clusters with pools of type `replicated` with erasure_code_profile defined, for example:


1. http://telemetry.front.sepia.ceph.com:4000/d/hyqCQ97Mk/raw-cluster-report?orgId=1&var-id=235334
<pre>
        {
            "pool": 3,
            "size": 3,
            "type": "replicated",
            "pg_num": 256,
            "pgp_num": 256,
            "min_size": 1,
            "cache_mode": "none",
            "target_max_bytes": 0,
            "pg_autoscale_mode": "warn",
            "target_max_objects": 0,
            "erasure_code_profile": {
                "k": "4",
                "m": "2",
                "plugin": "clay",
                "crush-failure-domain": "osd"
            }
        }
</pre>


2. http://telemetry.front.sepia.ceph.com:4000/d/hyqCQ97Mk/raw-cluster-report?orgId=1&var-id=136123
<pre>
      {
            "pool": 23,
            "size": 3,
            "type": "replicated",
            "pg_num": 32,
            "pgp_num": 32,
            "min_size": 2,
            "cache_mode": "none",
            "target_max_bytes": 0,
            "pg_autoscale_mode": "warn",
            "target_max_objects": 0,
            "erasure_code_profile": {
                "k": "2",
                "m": "1",
                "plugin": "jerasure",
                "technique": "reed_sol_van"
            }
        }

</pre>

Not sure this is a bug, but we should try to reproduce this and understand the cluster's behavior with these settings.

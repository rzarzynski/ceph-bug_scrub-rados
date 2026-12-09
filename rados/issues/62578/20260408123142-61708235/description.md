<pre>
2023-08-22T15:33:52.003+0000 7ffbe2517700  7 mon.a@0(leader).osd e214 prepare_update mon_command({"prefix": "osd pg-upmap-items", "format": "json", "pgid": "31.23", "id": [0, 7]} v 0) v1 from mgr.4100 172.21.15.70:0/33077
...
2023-08-22T15:33:53.187+0000 7ffbe2517700 20 mon.a@0(leader).mgrstat health checks:
{
    "PG_DEGRADED": {
        "severity": "HEALTH_WARN",
        "summary": {
            "message": "Degraded data redundancy: 1 pg degraded",
            "count": 1
        },
        "detail": [
            {
                "message": "pg 31.23 is active+recovering+degraded, acting [7,3]"
            }
        ]
    }
}
</pre>

From: /teuthology/yuriw-2023-08-22_14:48:56-fs-pacific-release-distro-default-smithi/7376330/remote/smithi070/log/ceph-mon.a.log.gz

I am loath to silence PG_DEGRADED across the board. Is there a way to avoid this warning otherwise?

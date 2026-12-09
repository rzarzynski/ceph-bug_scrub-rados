/a/yuriw-2022-08-24_16:39:47-rados-wip-yuri4-testing-2022-08-24-0707-pacific-distro-default-smithi/6990392
Description: rados/thrash-erasure-code/{ceph clusters/{fixed-2 openstack} fast/normal mon_election/connectivity msgr-failures/osd-dispatch-delay objectstore/bluestore-hybrid rados recovery-overrides/{more-partial-recovery} supported-random-distro$/{ubuntu_latest} thrashers/fastread thrashosds-health workloads/ec-rados-plugin=jerasure-k=2-m=1}

This pg was stuck in "recovery_unfound".
<pre><code class="text">
{
  "pgs_by_state": [
    {
      "state_name": "active+clean",
      "count": 34
    },
    {
      "state_name": "active+recovery_unfound+degraded+remapped",
      "count": 1
    }
  ],
  "num_pgs": 35,
  "num_pools": 3,
  "num_objects": 522,
  "data_bytes": 1003550720,
  "bytes_used": 4710404096,
  "bytes_avail": 575110180864,
  "bytes_total": 579820584960,
  "degraded_objects": 2,
  "degraded_total": 1566,
  "degraded_ratio": 0.001277139208173691,
  "misplaced_objects": 28,
  "misplaced_total": 1566,
  "misplaced_ratio": 0.017879948914431672,
  "unfound_objects": 1,
  "unfound_total": 522,
  "unfound_ratio": 0.001915708812260536
}
</code></pre>

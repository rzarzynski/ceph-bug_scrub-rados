Since tracker 71616 has already merged, and we are still seeing warnings during the upgrade suite:

<pre>
2026-05-24T20:50:00.000109+0000 mon.a (mon.0) 6227 : cluster [WRN]     pg 1.5 is stuck peering for 2m, current state remapped+peering, last acting [2,6]" in cluster log
</pre>
/a/yuriw-2026-05-24_18:07:59-upgrade-tentacle-release-distro-default-trial/
[235648,235646,235645,235643,235639,235635,235633,235630,235625,235623,235621,235616,235613,235606,235601,235593,235590,235589,235587,235580,235579,235572,235571,235568,235566,235559,235555,235554,235552,235551]

<pre>
"2026-05-24T20:23:54.414928+0000 mon.a (mon.0) 3407 : cluster [WRN] Health check failed: 1/93499 objects unfound (0.001%) (OBJECT_UNFOUND)" in cluster log
</pre>
/a/yuriw-2026-05-24_18:07:59-upgrade-tentacle-release-distro-default-trial/
[235640,235618]

<pre>
"2026-05-24T19:50:00.000063+0000 mon.a (mon.0) 853 : cluster [WRN] Health detail: HEALTH_WARN 1 filesystem is degraded" in cluster log
</pre>
/a/yuriw-2026-05-24_18:07:59-upgrade-tentacle-release-distro-default-trial/235636

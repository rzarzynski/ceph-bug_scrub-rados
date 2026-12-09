/a/lflores-2026-01-21_20:56:39-rados-main-distro-default-trial/11882
<pre>
2026-01-22T00:51:04.601 INFO:teuthology.orchestra.run.trial178.stdout:2026-01-22T00:49:41.928640+0000 mon.a (mon.0) 154 : cluster [WRN] Health check failed: 3 pool(s) nearfull (POOL_NEARFULL)
</pre>

We should evaluate the workload that was being run here and see if it needs to be adjusted or if the warning is expected.

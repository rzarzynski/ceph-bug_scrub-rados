<pre>

teuthology.exceptions.CommandFailedError: Command failed (workunit test scrub/osd-scrub-repair.sh) on smithi023 with status 1: 'mkdir -p -- /home/ubuntu/cephtest/mnt.0/clien
2020-10-21T04:18:14.548 ERROR:teuthology.run_tasks: Sentry event: https://sentry.ceph.com/sentry/sepia/?query=a2bcedcc2ee740e8b75bcd3cda1ab744
</pre>
<pre>

020-10-21T04:18:12.180 INFO:tasks.workunit.client.0.smithi023.stdout:PG_STAT  OBJECTS  MISSING_ON_PRIMARY  DEGRADED  MISPLACED  UNFOUND  BYTES  OMAP_BYTES*  OMAP_KEYS*  LOG
2020-10-21T04:18:12.180 INFO:tasks.workunit.client.0.smithi023.stdout:1.0            1                   0         0          0        0      7            0           0    1
2020-10-21T04:18:12.181 INFO:tasks.workunit.client.0.smithi023.stdout:
2020-10-21T04:18:12.181 INFO:tasks.workunit.client.0.smithi023.stdout:* NOTE: Omap statistics are gathered during deep scrub and may be inaccurate soon afterwards depending
2020-10-21T04:18:12.182 INFO:tasks.workunit.client.0.smithi023.stderr:dumped pgs

</pre>

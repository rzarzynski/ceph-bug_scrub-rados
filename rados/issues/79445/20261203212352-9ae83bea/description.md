/a/yuriw-2026-08-08_14:04:25-rados-wip-yuri3-testing-20260808.022747-main-distro-default-trial/446707
<pre>
2026-08-09T12:52:13.375 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_1fcba62fdc66bf66c0e46aa34af7211788698d08/teuthology/run_tasks.py", line 105, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_1fcba62fdc66bf66c0e46aa34af7211788698d08/teuthology/run_tasks.py", line 83, in run_one_task
    return task(**kwargs)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_294bee91af5b0a988af1f054783ff93011723b1f/qa/tasks/osd_recovery.py", line 168, in test_incomplete_pgs
    assert not manager.is_recovered()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
</pre>

This test induces incomplete PGs and causes the cluster to go into a state of recovery. At one point, the test moves data back to OSDs 0 and 1.
At this point, we expect the cluster to be in a state of recovery. However, the assert fails this check at line 168:
<pre>
107 def test_incomplete_pgs(ctx, config):
108     """
109     Test handling of incomplete pgs.  Requires 4 osds.
110     """
...
159     # move it back
160     manager.raw_cluster_cmd('osd', 'in', '0', '1')
161     manager.raw_cluster_cmd('osd', 'out', '2', '3')
162     time.sleep(10)
163     manager.flush_pg_stats([0, 1, 2, 3], [2, 3])
164     time.sleep(10)
165     manager.wait_for_active()
166 
167     assert not manager.is_clean()
168     assert not manager.is_recovered()
</pre>

This is where the logic is for the "is_recovered()" check. Essentially, we fetch all the PGs and iterate through their states,
checking them against certain states that would mean they are still recovering. If the PG is "active", and not
in "backfilling, recover, or stale" state, then the logic says that the PGs are recovered.
<pre>
    def is_recovered(self):
        """
        True if all pgs have recovered
        """ 
        pgs = self.get_pg_stats()
        return self._get_num_active_recovered(pgs) == len(pgs)
</pre>
<pre>
    def _get_num_active_recovered(self, pgs):
        num = 0
        for pg in pgs:
            if (pg['state'].count('active') and
                    not pg['state'].count('recover') and
                    not pg['state'].count('backfilling') and
                    not pg['state'].count('stale')):
                num += 1
        return num
</pre>

Looking at the last recorded pg_by_state in the teuthology.log, they were either "active+clean or "active+remapped+backfill_wait", which
does not fit the logic above:
<pre>
'pgmap': {'pgs_by_state': [{'state_name': 'active+remapped+backfill_wait', 'count': 6}, {'state_name': 'active+clean', 'count': 2}]
</pre>

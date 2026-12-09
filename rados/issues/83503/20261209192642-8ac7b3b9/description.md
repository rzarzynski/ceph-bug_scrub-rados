/a/skanta-2026-11-22_04:19:22-rados-wip-bharath34-testing-20261121.051311-main-distro-default-trial
['780941', '780953', '780948', '780964', '780943', '780945', '780940']

<pre>
2026-11-22T04:51:34.882 DEBUG:teuthology.orchestra.run.trial018:> dd if=/home/ubuntu/cephtest/archive/cbt/results/00000000/id-31cd68af/seq/perf.trial018.front.sepia.ceph.com/perf_stat.13237 of=/dev/stdout
2026-11-22T04:51:34.928 ERROR:teuthology.run_tasks:Manager failed: cbt
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/run_tasks.py", line 160, in run_tasks
    suppress = manager.__exit__(*exc_info)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/task/__init__.py", line 132, in __exit__
    self.end()
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_22164e7814881b60685c8d80ef68c5e8a3260cc6/qa/tasks/cbt.py", line 263, in end
    cbt_performance.collect(self.ctx, self.config)
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_22164e7814881b60685c8d80ef68c5e8a3260cc6/qa/tasks/cbt_performance.py", line 35, in collect
    cbt_results_arry = self.read_results(ctx, config)
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_22164e7814881b60685c8d80ef68c5e8a3260cc6/qa/tasks/cbt_performance.py", line 99, in read_results
    , "total_cpu_cycles": self.read_total_cpu_cycles(ctx, config, os.path.dirname(json_output_path))
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_22164e7814881b60685c8d80ef68c5e8a3260cc6/qa/tasks/cbt_performance.py", line 133, in read_total_cpu_cycles
    total_cpu_cycles = total_cpu_cycles + int(cpu_cycles.replace(',', ''))
                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ValueError: invalid literal for int() with base 10: '<not supported>      cpu-cycles                       #      nan GHz'

</pre>

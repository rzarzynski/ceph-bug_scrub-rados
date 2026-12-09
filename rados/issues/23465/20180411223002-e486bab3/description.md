I see latest commit https://github.com/ceph/ceph/commit/c6760eba50860d40e25483c3e4cee772f3ad4468#diff-289c6ff15fd25acee61b31126e02dd06
but unsure how it can break this.

Run: http://pulpito.ceph.com/yuriw-2018-03-26_17:15:42-powercycle-wip_master-yuriw_3.24.18-distro-basic-smithi/
Jobs: '2325406', '2325404', '2325405'
Logs: yuriw-2018-03-26_17:15:42-powercycle-wip_master-yuriw_3.24.18-distro-basic-smithi/2325406/


<pre>
2018-03-26T17:42:37.491 ERROR:teuthology.run_tasks:Manager failed: internal.archive
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 159, in run_tasks
    suppress = manager.__exit__(*exc_info)
  File "/usr/lib/python2.7/contextlib.py", line 24, in __exit__
    self.gen.next()
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/task/internal/__init__.py", line 365, in archive
    fetch_binaries_for_coredumps(path, rem)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/task/internal/__init__.py", line 312, in fetch_binaries_for_coredumps
    dump_program = dump_out.split("from '")[1].split(' ')[0]
AttributeError: 'tuple' object has no attribute 'split'

</pre>

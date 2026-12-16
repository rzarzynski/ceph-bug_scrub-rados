Run: http://pulpito.ceph.com/teuthology-2019-07-10_05:10:03-ceph-disk-mimic-distro-basic-mira/
Jobs: '4108064', '4108060', '4108062'
Logs: http://qa-proxy.ceph.com/teuthology/teuthology-2019-07-10_05:10:03-ceph-disk-mimic-distro-basic-mira/4108064/teuthology.log

<pre>
2019-07-10T18:11:46.933 INFO:tasks.workunit.client.0.mira109.stdout:  Complete output from command /usr/bin/python -u -c "import setuptools, tokenize;__file__='/tmp/pip-build-o9ggCd/unknown/setup.py';exec(compile(getattr(tokenize, 'open', open)(__file__).read().replace('\r\n', '\n'), __file__, 'exec'))" bdist_wheel -d /tmp/tmpRgUaC8pip-wheel- --python-tag cp27:
2019-07-10T18:11:46.933 INFO:tasks.workunit.client.0.mira109.stdout:  Traceback (most recent call last):
2019-07-10T18:11:46.933 INFO:tasks.workunit.client.0.mira109.stdout:    File "<string>", line 1, in <module>
2019-07-10T18:11:46.933 INFO:tasks.workunit.client.0.mira109.stdout:  IOError: [Errno 2] No such file or directory: '/tmp/pip-build-o9ggCd/unknown/setup.py'
2019-07-10T18:11:46.934 INFO:tasks.workunit.client.0.mira109.stdout:
2019-07-10T18:11:46.934 INFO:tasks.workunit.client.0.mira109.stdout:  ----------------------------------------
2019-07-10T18:11:46.934 INFO:tasks.workunit.client.0.mira109.stderr:  Failed building wheel for unknown
2019-07-10T18:11:46.934 INFO:tasks.workunit.client.0.mira109.stdout:  Running setup.py clean for unknown
2019-07-10T18:11:47.087 INFO:tasks.workunit.client.0.mira109.stdout:  Complete output from command /usr/bin/python -u -c "import setuptools, tokenize;__file__='/tmp/pip-build-o9ggCd/unknown/setup.py';exec(compile(getattr(tokenize, 'open', open)(__file__).read().replace('\r\n', '\n'), __file__, 'exec'))" clean --all:
2019-07-10T18:11:47.088 INFO:tasks.workunit.client.0.mira109.stdout:  Traceback (most recent call last):
2019-07-10T18:11:47.088 INFO:tasks.workunit.client.0.mira109.stdout:    File "<string>", line 1, in <module>
2019-07-10T18:11:47.088 INFO:tasks.workunit.client.0.mira109.stdout:  IOError: [Errno 2] No such file or directory: '/tmp/pip-build-o9ggCd/unknown/setup.py'
2019-07-10T18:11:47.088 INFO:tasks.workunit.client.0.mira109.stdout:
2019-07-10T18:11:47.088 INFO:tasks.workunit.client.0.mira109.stdout:  ----------------------------------------
2019-07-10T18:11:47.089 INFO:tasks.workunit.client.0.mira109.stderr:  Failed cleaning build dir for unknown
2019-07-10T18:11:47.090 INFO:tasks.workunit.client.0.mira109.stdout:  Running setup.py bdist_wheel for more-itertools: started
2019-07-10T18:11:47.419 INFO:tasks.workunit.client.0.mira109.stdout:  Running setup.py bdist_wheel for more-itertools: finished with status 'done'
2019-07-10T18:11:47.421 INFO:tasks.workunit.client.0.mira109.stdout:  Stored in directory: /root/.cache/pip/wheels/24/81/f9/31156191c5b894e14f96bc60b3fd4ea388d4e0a8db5ba99b37
2019-07-10T18:11:47.437 INFO:tasks.workunit.client.0.mira109.stdout:  Running setup.py bdist_wheel for scandir: started
2019-07-10T18:11:48.290 INFO:tasks.workunit.client.0.mira109.stdout:  Running setup.py bdist_wheel for scandir: finished with status 'done'
2019-07-10T18:11:48.291 INFO:tasks.workunit.client.0.mira109.stdout:  Stored in directory: /root/.cache/pip/wheels/91/95/75/19c98a91239878abbc7c59970abd3b4e0438a7dd5b61778335
2019-07-10T18:11:48.298 INFO:tasks.workunit.client.0.mira109.stdout:Successfully built unknown more-itertools scandir
2019-07-10T18:11:48.298 INFO:tasks.workunit.client.0.mira109.stdout:Failed to build unknown
2019-07-10T18:11:48.299 INFO:tasks.workunit.client.0.mira109.stdout:Installing collected packages: py, packaging, attrs, more-itertools, atomicwrites, scandir, pathlib2, colorama, contextlib2, zipp, configparser, importlib-metadata, pluggy, wcwidth, unknown
2019-07-10T18:11:49.438 INFO:tasks.workunit.client.0.mira109.stdout:Successfully installed atomicwrites-1.3.0 attrs-19.1.0 colorama-0.4.1 configparser-3.7.4 contextlib2-0.5.5 importlib-metadata-0.18 more-itertools-7.1.0 packaging-19.0 pathlib2-2.3.4 pluggy-0.12.0 py-1.8.0 scandir-1.10.0 unknown-5.0.1 wcwidth-0.1.7 zipp-0.5.2
2019-07-10T18:11:49.690 INFO:tasks.workunit.client.0.mira109.stderr:You are using pip version 8.1.1, however version 19.1.1 is available.
2019-07-10T18:11:49.690 INFO:tasks.workunit.client.0.mira109.stderr:You should consider upgrading via the 'pip install --upgrade pip' command.
2019-07-10T18:11:49.721 INFO:tasks.workunit.client.0.mira109.stderr:+ python -m pytest --version
2019-07-10T18:11:49.741 INFO:tasks.workunit.client.0.mira109.stderr:/usr/bin/python: No module named pytest
2019-07-10T18:11:49.743 INFO:tasks.workunit.client.0.mira109.stderr:++ id -u
2019-07-10T18:11:49.745 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo chown 1000 /etc/ceph/ceph.conf
2019-07-10T18:11:49.757 INFO:tasks.workunit.client.0.mira109.stderr:+ test -f /etc/ceph/ceph.client.admin.keyring
2019-07-10T18:11:49.757 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo cp /etc/ceph/ceph.keyring /etc/ceph/ceph.client.admin.keyring
2019-07-10T18:11:49.761 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo test -f /var/lib/ceph/bootstrap-osd/ceph.keyring
2019-07-10T18:11:49.776 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo ceph-create-keys --id a
2019-07-10T18:11:49.915 INFO:tasks.workunit.client.0.mira109.stderr:INFO:ceph-create-keys:Key exists already: /etc/ceph/ceph.client.admin.keyring
2019-07-10T18:11:49.916 INFO:tasks.workunit.client.0.mira109.stderr:INFO:ceph-create-keys:Talking to monitor...
2019-07-10T18:11:50.259 INFO:tasks.workunit.client.0.mira109.stderr:INFO:ceph-create-keys:Talking to monitor...
2019-07-10T18:11:50.602 INFO:tasks.workunit.client.0.mira109.stderr:INFO:ceph-create-keys:Talking to monitor...
2019-07-10T18:11:50.946 INFO:tasks.workunit.client.0.mira109.stderr:INFO:ceph-create-keys:Talking to monitor...
2019-07-10T18:11:51.308 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo ceph osd crush rm osd.0
2019-07-10T18:11:52.635 INFO:tasks.workunit.client.0.mira109.stderr:removed item id 0 name 'osd.0' from crush map
2019-07-10T18:11:52.657 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo ceph osd crush rm osd.1
2019-07-10T18:11:53.652 INFO:tasks.workunit.client.0.mira109.stderr:removed item id 1 name 'osd.1' from crush map
2019-07-10T18:11:53.673 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo cp /home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk/60-ceph-by-partuuid.rules /lib/udev/rules.d
2019-07-10T18:11:53.684 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo udevadm control --reload
2019-07-10T18:11:53.693 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo perl -pi -e 's|pid file.*|pid file = /var/run/ceph/\$cluster-\$name.pid|' /etc/ceph/ceph.conf
2019-07-10T18:11:53.709 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo env PATH=/home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk:/home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk/..:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/sbin PYTHONWARNINGS=ignore python -m pytest -s -v --rootdir=/home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk /home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk/ceph-disk-test.py
2019-07-10T18:11:53.733 INFO:tasks.workunit.client.0.mira109.stderr:/usr/bin/python: No module named pytest
2019-07-10T18:11:53.734 INFO:tasks.workunit.client.0.mira109.stderr:+ result=1
2019-07-10T18:11:53.734 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo rm -rf /home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk/.pytest_cache
2019-07-10T18:11:53.743 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo rm -f /lib/udev/rules.d/60-ceph-by-partuuid.rules
2019-07-10T18:11:53.751 INFO:tasks.workunit.client.0.mira109.stderr:++ id -u
2019-07-10T18:11:53.753 INFO:tasks.workunit.client.0.mira109.stderr:+ sudo chown -R 1000 /home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk
2019-07-10T18:11:53.764 INFO:tasks.workunit.client.0.mira109.stderr:+ exit 1
2019-07-10T18:11:53.765 DEBUG:teuthology.orchestra.run:got remote process result: 1
2019-07-10T18:11:53.766 INFO:tasks.workunit:Stopping ['ceph-disk/ceph-disk.sh'] on client.0...
2019-07-10T18:11:53.766 INFO:teuthology.orchestra.run.mira109:Running:
2019-07-10T18:11:53.766 INFO:teuthology.orchestra.run.mira109:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.0 /home/ubuntu/cephtest/clone.client.0
2019-07-10T18:11:54.019 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 86, in run_tasks
    manager = run_one_task(taskname, ctx=ctx, config=config)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/run_tasks.py", line 65, in run_one_task
    return task(**kwargs)
  File "/home/teuthworker/src/git.ceph.com_ceph_mimic/qa/tasks/workunit.py", line 136, in task
    cleanup=cleanup)
  File "/home/teuthworker/src/git.ceph.com_ceph_mimic/qa/tasks/workunit.py", line 286, in _spawn_on_all_clients
    timeout=timeout)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/parallel.py", line 85, in __exit__
    for result in self:
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/parallel.py", line 99, in next
    resurrect_traceback(result)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/parallel.py", line 22, in capture_traceback
    return func(*args, **kwargs)
  File "/home/teuthworker/src/git.ceph.com_ceph_mimic/qa/tasks/workunit.py", line 409, in _run_tests
    label="workunit test {workunit}".format(workunit=workunit)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/remote.py", line 205, in run
    r = self._runner(client=self.ssh, name=self.shortname, **kwargs)
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 437, in run
    r.wait()
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 162, in wait
    self._raise_for_status()
  File "/home/teuthworker/src/git.ceph.com_git_teuthology_master/teuthology/orchestra/run.py", line 184, in _raise_for_status
    node=self.hostname, label=self.label
CommandFailedError: Command failed (workunit test ceph-disk/ceph-disk.sh) on mira109 with status 1: 'mkdir -p -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=50a5911ca9ff6fa7ef5dd861bad5c1ec4db45000 TESTDIR="/home/ubuntu/cephtest" CEPH_ARGS="--cluster ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/workunits/ceph-disk/ceph-disk.sh'
</pre>

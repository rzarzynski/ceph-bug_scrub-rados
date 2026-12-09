Based on @dgalloway analysis here https://tracker.ceph.com/issues/83013#note-12, v20.2.0 was never built for Rocky 10. 
The test either has to use a tentacle build version that has Rocky builds or not use Rocky distro 

/a/skanta-2026-11-22_03:57:27-rados-wip-bharath9-testing-20261121.044028-main-distro-default-trial/780787

<pre>
2026-11-22T04:04:47.907 INFO:teuthology.packaging:tag: v20.2.0
2026-11-22T04:04:47.907 INFO:teuthology.packaging:branch: None
2026-11-22T04:04:47.907 INFO:teuthology.packaging:sha1: 1d865abee15614c736fbb4529e78ba74bab2078a
2026-11-22T04:04:48.100 DEBUG:teuthology.repo_utils:git ls-remote https://github.com/ceph/ceph-ci v20.2.0^{} -> 69f84cc2651aa259a15bc192ddaabd3baba07489
2026-11-22T04:04:48.101 DEBUG:teuthology.packaging:Querying https://shaman.ceph.com/api/search?status=ready&project=ceph&flavor=default&distros=rocky%2F10%2Fx86_64&sha1=69f84cc2651aa259a15bc192ddaabd3baba07489
2026-11-22T04:04:48.104 DEBUG:teuthology.task.install.rpm:_update_package_list_and_install: config is {'branch': None, 'cleanup': None, 'debuginfo': None, 'downgrade_packages': [], 'exclude_packages': ['librados3', 'ceph-mgr-dashboard', 'ceph-mgr-diskprediction-local', 'ceph-mgr-rook', 'ceph-mgr-cephadm', 'ceph-osd-classic', 'cephadm', 'ceph-volume'], 'extra_packages': ['librados2'], 'extra_system_packages': [], 'extras': None, 'enable_coprs': [], 'flavor': 'default', 'install_ceph_packages': True, 'packages': {}, 'project': 'ceph', 'repos_only': False, 'sha1': '1d865abee15614c736fbb4529e78ba74bab2078a', 'tag': 'v20.2.0', 'wait_for_package': False}
2026-11-22T04:04:48.104 WARNING:teuthology.packaging:More than one of ref, tag, branch, or sha1 supplied; using tag
2026-11-22T04:04:48.104 INFO:teuthology.packaging:ref: None
2026-11-22T04:04:48.104 INFO:teuthology.packaging:tag: v20.2.0
2026-11-22T04:04:48.104 INFO:teuthology.packaging:branch: None
2026-11-22T04:04:48.104 INFO:teuthology.packaging:sha1: 1d865abee15614c736fbb4529e78ba74bab2078a
2026-11-22T04:04:48.105 DEBUG:teuthology.packaging:Querying https://shaman.ceph.com/api/search?status=ready&project=ceph&flavor=default&distros=rocky%2F10%2Fx86_64&sha1=69f84cc2651aa259a15bc192ddaabd3baba07489
2026-11-22T04:04:48.106 DEBUG:teuthology.task.install.rpm:_update_package_list_and_install: config is {'branch': None, 'cleanup': None, 'debuginfo': None, 'downgrade_packages': [], 'exclude_packages': ['librados3', 'ceph-mgr-dashboard', 'ceph-mgr-diskprediction-local', 'ceph-mgr-rook', 'ceph-mgr-cephadm', 'ceph-osd-classic', 'cephadm', 'ceph-volume'], 'extra_packages': ['librados2'], 'extra_system_packages': [], 'extras': None, 'enable_coprs': [], 'flavor': 'default', 'install_ceph_packages': True, 'packages': {}, 'project': 'ceph', 'repos_only': False, 'sha1': '1d865abee15614c736fbb4529e78ba74bab2078a', 'tag': 'v20.2.0', 'wait_for_package': False}
2026-11-22T04:04:48.106 WARNING:teuthology.packaging:More than one of ref, tag, branch, or sha1 supplied; using tag
2026-11-22T04:04:48.106 INFO:teuthology.packaging:ref: None
2026-11-22T04:04:48.106 INFO:teuthology.packaging:tag: v20.2.0
2026-11-22T04:04:48.107 INFO:teuthology.packaging:branch: None
2026-11-22T04:04:48.107 INFO:teuthology.packaging:sha1: 1d865abee15614c736fbb4529e78ba74bab2078a
2026-11-22T04:04:48.107 DEBUG:teuthology.packaging:Querying https://shaman.ceph.com/api/search?status=ready&project=ceph&flavor=default&distros=rocky%2F10%2Fx86_64&sha1=69f84cc2651aa259a15bc192ddaabd3baba07489
2026-11-22T04:04:48.344 ERROR:teuthology.contextutil:Saw exception from nested tasks
Traceback (most recent call last):
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/contextutil.py", line 30, in nested
    vars.append(enter())
                ^^^^^^^
  File "/usr/lib/python3.12/contextlib.py", line 137, in __enter__
    return next(self.gen)
           ^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/task/install/__init__.py", line 198, in install
    install_packages(ctx, package_list, config)
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/task/install/__init__.py", line 69, in install_packages
    with parallel() as p:
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 84, in __exit__
    for result in self:
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 98, in __next__
    resurrect_traceback(result)
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 30, in resurrect_traceback
    raise exc.exc_info[1]
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/parallel.py", line 23, in capture_traceback
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/home/teuthworker/src/git.ceph.com_teuthology_fd65beb19688292a448d6ba62b864cdb1b210723/teuthology/task/install/rpm.py", line 251, in _update_package_list_and_install
    log.info('Pulling from %s', builder.base_url)

</pre>

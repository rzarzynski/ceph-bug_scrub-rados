Similar to https://tracker.ceph.com/issues/79946.

/a/skanta-2026-09-11_21:46:15-rados-wip-bharath10-testing-20260910.230227-main-distro-default-trial/552955

<pre>
  description: rados/thrash-erasure-code-isa/{arch/x86_64 ceph clusters/{fixed-4} ec_optimizations/ec_optimizations_on
    mon_election/connectivity msgr-failures/osd-dispatch-delay objectstore/{bluestore/{alloc$/{hybrid}
    base mem$/{normal-2} onode-segment$/{512K} write$/{v1/{compr$/{yes$/{snappy}} v1}}}}
    rados recovery-overrides/{more-partial-recovery} supported-random-distro/{ubuntu_24.04}
    thrashers/pggrow_host thrashosds-health workloads/ec-rados-plugin=isa-k=10-m=4}
</pre>

Authentication failures seem to be causing the daemons to die, which results in many PGs being marked down. Test times out after PGs fail to recover.

osd.5:

<pre>
2026-09-12T00:42:35.936+0000 7b7307dcc6c0  0 RKR(0x5617c93a4780).get_service_secret could not find secret_id=15
2026-09-12T00:42:35.936+0000 7b7307dcc6c0  0 cephx: verify_authorizer could not get service secret for service osd secret_id=15
2026-09-12T00:42:35.936+0000 7b7307dcc6c0 10 monclient: handle_auth_request bad authorizer on 0x5617f747ac00
</pre>

<pre>
2026-09-12T00:42:24.132 INFO:tasks.ceph.osd.5.trial056.stderr:2026-09-12T00:42:24.134+0000 7b7307dcc6c0 -1 monclient(hunting): handle_auth_bad_method failed to auth with my available methods: (13) Permission denied
2026-09-12T00:42:24.132 INFO:tasks.ceph.osd.5.trial056.stderr:2026-09-12T00:42:24.134+0000 7b73055816c0 -1 monclient(hunting): handle_auth_bad_method failed to auth with my available methods: (13) Permission denied
2026-09-12T00:42:24.132 INFO:tasks.ceph.osd.5.trial056.stderr:2026-09-12T00:42:24.134+0000 7b7307dcc6c0 -1 monclient(hunting): handle_auth_bad_method failed to auth with my available methods: (13) Permission denied
...
2026-09-12T00:49:34.712 INFO:tasks.ceph.mon.c.trial134.stderr:2026-09-12T00:49:34.713+0000 73a38bca96c0 -1 mon.c@2(leader).osd e1896 no beacon from osd.5 since 2026-09-12T00:34:34.447815+0000, 900.265854 seconds ago.  marking down
</pre>

Many PGs in down+remapped:

<pre>
2026-09-12T02:18:16.472 INFO:tasks.ceph.ceph_manager.ceph:PG 3.31 is not active+clean
</pre>

Then timeout:

<pre>
2026-09-12T02:18:16.474 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 1505, in _do_thrash
    self.ceph_manager.wait_for_recovery(
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 3040, in wait_for_recovery
    assert now - start < timeout, \
           ^^^^^^^^^^^^^^^^^^^^^
AssertionError: wait_for_recovery: failed before timeout expired

2026-09-12T02:18:16.474 ERROR:tasks.thrashosds.thrasher:exception:
Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 1384, in do_thrash
    self._do_thrash()
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
           ^^^^^^^^^^
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 1505, in _do_thrash
    self.ceph_manager.wait_for_recovery(
  File "/home/teuthworker/src/github.com_ceph_ceph-ci_d4c13386e259c1acaed3e87afb23ed03c5bc693f/qa/tasks/ceph_manager.py", line 3040, in wait_for_recovery
    assert now - start < timeout, \
           ^^^^^^^^^^^^^^^^^^^^^
AssertionError: wait_for_recovery: failed before timeout expired
</pre>

Bob's one sentence summary:

<pre>
The _rotate_secret adding auth rotation at 00:38:48 evicted the auth secret_id=4 that encrypted osd.5's ticket while osd.5's monclient had been unable to deliver the renewed
ticket back to itself for 4+ minutes due to reply delivery failure under SIGHUP storm and map churn — permanently locking osd.5 out of all monitors, stopping its beacons,
and setting off a cascade that repeated every ~11 minutes until 6 OSDs were down, exceeding the EC pool's m=4 tolerance and sending all 115 PGs to down+remapped.
</pre>

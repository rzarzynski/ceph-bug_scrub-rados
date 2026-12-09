/a/skanta-2025-03-22_15:42:53-rados-wip-bharath3-testing-2025-03-22-1505-squid-distro-default-smithi/8202693

<pre>
2025-03-22T17:34:18.688 INFO:tasks.thrashosds.thrasher:Traceback (most recent call last):
  File "/home/teuthworker/src/github.com_ceph_ceph-c_a7af0dc13f7ae682fa45759b59d82bd9eb231ecf/qa/tasks/ceph_manager.py", line 192, in wrapper
    return func(self)
  File "/home/teuthworker/src/github.com_ceph_ceph-c_a7af0dc13f7ae682fa45759b59d82bd9eb231ecf/qa/tasks/ceph_manager.py", line 1425, in _do_thrash
    self.test_map_discontinuity()
  File "/home/teuthworker/src/github.com_ceph_ceph-c_a7af0dc13f7ae682fa45759b59d82bd9eb231ecf/qa/tasks/ceph_manager.py", line 1205, in test_map_discontinuity
    self.ceph_manager.wait_for_clean(
  File "/home/teuthworker/src/github.com_ceph_ceph-c_a7af0dc13f7ae682fa45759b59d82bd9eb231ecf/qa/tasks/ceph_manager.py", line 2847, in wait_for_clean
    assert time.time() - start < timeout, \
AssertionError: wait_for_clean: failed before timeout expired

</pre>

it looks like we had a bug previously with the same symptoms, but not in the exact path of osd thrasher: https://tracker.ceph.com/issues/51904
the fix was to increase the timeout. but here the code mentions:

<pre>
    def test_map_discontinuity(self):
        """
        1) Allows the osds to recover
        2) kills an osd
        3) allows the remaining osds to recover
        4) waits for some time
        5) revives the osd
        This sequence should cause the revived osd to have to handle
        a map gap since the mons would have trimmed
        """
        self.log("test_map_discontinuity")
        while len(self.in_osds) < (self.minin + 1):
            self.in_osd()
        self.log("Waiting for recovery")
        self.ceph_manager.wait_for_all_osds_up(
            timeout=self.config.get('timeout')
            )
        *# now we wait 20s for the pg status to change, if it takes longer,
        # the test *should* fail!*
        time.sleep(20)
        self.ceph_manager.wait_for_clean(
            timeout=self.config.get('timeout')
            )
</pre>

We need a deeper look into the pgs that still are not clean. maybe we have an issue.

<pre>
https://github.com/ceph/ceph/pull/72644 (QA for pools over zones) is locked for review. These tests, rows F1 to F4,
N3, S3 and U2 of the test record on https://tracker.ceph.com/issues/82982, go in a fix-pack PR
instead:

- rados/thrash-stretch and rados/thrash-erasure-code-stretch: zones of type datacenter, zone or rack; pools on
  hand-written rules (taking each zone, choosing the zones, choosing them in a device class, and erasure rules),
  also in global stretch mode, checked at the end to have kept their rule; a lost zone marked out, then back;
  num_zones taken to one zone and back under the workload; EC k=4 m=2 and k=6 m=2, also under the OSD thrasher.
- upgrade/umbrella-x: a rules job (pools on existing rules of every kind) and stretch-zone-loss (a zone lost
  before the commit, whose Umbrella OSDs must stay down after it).
</pre>

Raised by Claude Code (https://claude.com/claude-code).

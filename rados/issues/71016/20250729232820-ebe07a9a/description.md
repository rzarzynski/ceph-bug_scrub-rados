In recent CephFS QA runs, the cluster warning "osds down" is being seen very
frequently. Being an unexpected warning it causes the job to be marked as
failed even though the job had actually passed. This warning wasn't seen
before at all or in very few numbers, unlike now. The warning occurs on
@fs:workloads@ jobs most of times and vanishes shortly after it occurs. The
PRs in the testing branch are not related to this issue.

Following are some examples from different runs (but all the runs have plenty more instances of it) -
https://pulpito.ceph.com/vshankar-2025-04-15_09:39:16-fs-wip-vshankar-testing-20250411.090237-debug-testing-default-smithi/8242083
https://pulpito.ceph.com/rishabh-2025-04-15_06:19:30-fs-wip-rishabh-testing-20250414.181222-debug-testing-default-smithi/8241913
https://pulpito.ceph.com/rishabh-2025-04-12_07:44:45-fs-wip-rishabh-testing-20250411.152937-debug-testing-default-smithi/8237189

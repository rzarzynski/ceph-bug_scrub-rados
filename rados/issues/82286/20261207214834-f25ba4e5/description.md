<pre>
Found testing https://github.com/ceph/ceph/pull/69112 (pool migration, not yet merged).

A second 'ceph osd pool migrate' of a pool, prepared in the same pending OSDMap update as the first,
looks the pool up in the committed map. It renames the pool a second time (.migrate-2), finds the
first migration's target pending under the pool's name and answers "pool already exists". Leaving,
it erases the pool's pending rename, so the update commits the source still under the pool's name
plus the new target with the same name.

Reproduce: two migrates of one pool 1 s apart with paxos_propose_interval 5
(TEST_pool_migrate_twice_in_one_update in qa/standalone/mon/osd-pool-create.sh).

Fix: a migrate of a pool whose rename is pending, or of a name that a pending pool has, waits for the
update and runs again. https://github.com/ceph/ceph/pull/73154
</pre>

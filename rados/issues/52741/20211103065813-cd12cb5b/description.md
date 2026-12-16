Steps to reproduce:

- Create a pool (either replicated or erasure)
- Introduce an inconsistency (e.g. put an object and then remove one replica or shard)
- Run pg deep-scrub to detect the inconsistency and the pg enter 'active+clean+inconsistent' state
- Restart the primary osd.
- After the osd is up again and the pg is peered it is in 'active+clean' state.

The expected result: the pg 'inconsistent' state is not lost after the primary osd restart.

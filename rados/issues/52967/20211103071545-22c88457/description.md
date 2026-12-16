<pre>
             973 active+clean
             146 active+remapped+backfill_wait
             4   active+remapped+backfilling
             2   remapped+premerge+backfill_wait+peered
</pre>
We should prioritize PGs in premerge state so that they backfill before others, since they are inactive.

Or, perhaps, that should apply to any peered (i.e., inactive) PG?

/a/sage-2021-10-18_15:49:41-orch:rook-wip-sage-testing-2021-10-18-1010-distro-basic-smithi/6448944
(seems to reproduce pretty frequently?)

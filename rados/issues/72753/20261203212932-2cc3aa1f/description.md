From conversation in slack reported by Bill Scales:

I've got a simple test case now that shows a number of problems that I'll need to debug further - details in the thread, but it shows that the calc_clone_subsets/calc_head_subsets isn't working because the head object is being recovered before the snapshot object:

<pre>
# Code first recovers the head object
calc_head_subsets 3:9d0fdbbd:::test1:head clone_overlap {2=[0~65536]}
calc_head_subsets 3:9d0fdbbd:::test1:head data_subset [0~69632]
calc_head_subsets 3:9d0fdbbd:::test1:head does not have prev 3:9d0fdbbd:::test1:2 overlap [0~65536]
skipping clone, nothing needs to clone
# Code then recovers the snapshot object
calc_clone_subsets 3:9d0fdbbd:::test1:2 clone_overlap {2=[0~65536]}
calc_clone_subsets 3:9d0fdbbd:::test1:2  data_subset [0~65536]  clone_subsets {}
</pre>

The code seems to be quite careful about the order in which it recovers the head object and then the snapshot objects - sadly it appears this is the wrong order for how calc_head_subsets and calc_clone_subsets work. I suspect that it doesn't matter whether the head or snapshot has the actual data or a clone of the data, so perhaps we can enhance the code so that regardless of what order objects are recovered it still re-creates clones.

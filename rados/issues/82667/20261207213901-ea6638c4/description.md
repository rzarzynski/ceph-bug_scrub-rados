Hi everyone,

I am new to Ceph, so I may be missing some context about the intended behavior or synchronization here. While reading @NetworkStack::get_worker()@ in @src/msg/async/Stack.cc@, I noticed a possible race affecting worker assignment. I would appreciate any corrections or guidance.

In both v17.2.8 and the main branch I checked, the function selects the worker with the lowest @references@ count while holding @pool_spin@, but increments that count after releasing the lock:

<pre><code class="cpp">
pool_spin.lock();
for (Worker* worker : workers) {
  unsigned worker_load = worker->references.load();
  if (worker_load < min_load) {
    current_best = worker;
    min_load = worker_load;
  }
}
pool_spin.unlock();
ceph_assert(current_best);
++current_best->references;
</code></pre>

If one caller is delayed between unlocking and incrementing, another caller can acquire the lock, observe the unchanged counts, and select the same worker. For example, with two workers initially at @[0, 0]@, two concurrent calls could produce @[2, 0]@ rather than @[1, 1]@. The atomic counter prevents lost increments, but the selection and reservation are not performed together.

My understanding is that outgoing connection creation is serialized within a single Messenger, but calls may still overlap between different Messengers sharing a NetworkStack, or between outgoing connection creation and the accept path. Please correct me if another synchronization mechanism prevents this.

This appears to be a connection-distribution issue rather than a memory-safety issue. Subsequent allocations may compensate for the imbalance, but existing stable connections are not actively moved for load balancing, so some skew could persist. I have reproduced the interleaving in a small standalone test using Ceph’s @spinlock@, but I have not measured its frequency or performance impact in a running Ceph cluster.

Would it make sense to move the increment into the critical section, for example:

<pre><code class="cpp">
pool_spin.lock();
for (Worker* worker : workers) {
  unsigned worker_load = worker->references.load();
  if (worker_load < min_load) {
    current_best = worker;
    min_load = worker_load;
  }
}
if (current_best) {
  ++current_best->references;
}
pool_spin.unlock();
ceph_assert(current_best);
return current_best;
</code></pre>

This would make selection and reservation mutually exclusive among calls to @get_worker()@. I understand that other counter updates can still happen concurrently, so this would not make the overall load estimate fully consistent.

If this behavior is intentional, or if my reasoning or proposed change is mistaken, I would be grateful if you could point it out. Thank you for your time—I look forward to your suggestions.

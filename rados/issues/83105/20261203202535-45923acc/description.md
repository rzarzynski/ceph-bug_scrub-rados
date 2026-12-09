An rbd-nbd instance hung permanently after the objecter byte throttle (objecter_inflight_op_bytes) was exhausted on a pool with the split_reads flag enabled. IO never recovered without restarting the client.

Root cause
----------
1. librados/neorados call Objecter::set_balanced_budget(), so _take_op_budget() -> _throttle_op() blocks in op_throttle_bytes.get() / op_throttle_ops.get() until budget is returned.

2. For a split read, the budget is taken for the parent op in _op_submit_with_budget() before SplitOp::create(). Sub-ops are submitted via _op_submit() without their own budget. The parent's budget is released only in _finish_op() of the parent op.

3. For normal ops, _finish_op() runs synchronously in the messenger thread (handle_osd_op_reply -> complete_op_reply -> _finish_op). For split ops, the last sub-op Finisher destroys the SplitOp, ~ECSplitOp/~ReplicaSplitOp -> SplitOp::complete() -> Objecter::op_post_split_op_complete(), which does boost::asio::post(service, ...). The parent's budget is therefore released only when a thread of Objecter::service runs that handler.

4. librbd's AsioEngine uses neorados::RADOS::get_io_context(), which is the same io_context (RadosClient::poolctx) as Objecter::service. With rbd_non_blocking_aio=true (default), QueueImageDispatch posts every IO to that io_context, so op_submit() and the blocking _throttle_op() run on the librados_thread_count threads (default 2).

Result: once the throttle is full, all io_context threads block in _throttle_op(), while the only handlers able to return budget (posted split-op completions) are queued on the same io_context and never run -> deadlock. The same applies to objecter_inflight_ops.

Introduced by 4c4b905c493 ("osdc: Extend op_post_submit to cope with successful Ops and move SplitOp decision point."), which moved throttling to the parent op and deferred completion via asio::post.

Relevant code
-------------
src/osdc/Objecter.cc  Objecter::_op_submit_with_budget()
src/osdc/Objecter.cc  Objecter::op_post_split_op_complete()
src/osdc/Objecter.cc  Objecter::_throttle_op()
src/osdc/Objecter.cc  Objecter::_finish_op()
src/osdc/SplitOp.cc   SplitOp::create(), SplitOp::complete()
src/osdc/SplitOp.h    ~ECSplitOp(), ~ReplicaSplitOp()
src/librbd/AsioEngine.cc, src/librbd/io/QueueImageDispatch.cc

Steps to reproduce (expected)
-----------------------------
- Pool with split_reads flag set (EC or replicated, non-primary reads allowed)
- rbd-nbd (or any librbd client) with default rbd_non_blocking_aio=true and librados_thread_count=2
- Low objecter_inflight_op_bytes (e.g. a few MiB) and a parallel large-read workload (e.g. fio, randread, bs=4M, iodepth=64)
- Client IO stalls; objecter_bytes throttle stays at max, asio threads are blocked in Throttle::get() from Objecter::_throttle_op()

Suggested fix
-------------
Release the parent op's throttle budget synchronously when the last sub-op completes (before asio::post), except for the -EAGAIN redrive path, which keeps the budget. Alternatively, run split-op completion on an executor not shared with Objecter clients.

Workarounds
-----------
- Clear the split_reads flag on the pool (eliminates the issue)
- Increase objecter_inflight_op_bytes / objecter_inflight_ops and librados_thread_count (reduces likelihood only)

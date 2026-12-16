@PG::requeue_ops()@ walks a waiting list back to front and calls @requeue_op()@ for each op. That keeps the batch's order only where @requeue_op()@ prepends.

Since @ace5dda8c8a@ (#72673, issue 81661), @requeue_op()@ appends an op to @waiting_for_readable@ or @waiting_for_coro_op@ when the batch comes from a waiting list examined before that gate. A batch @[a, b, c]@ requeued that way lands as @[c, b, a]@. Before that commit the same ops went through the op queue and were appended in order.

Reachability: @do_op()@ parks ops on @waiting_for_coro_op@ before @check_laggy()@ is consulted, and the peered, flush and active lists cannot hold ops while @waiting_for_readable@ does. So this is latent. With @osd_debug_op_order=false@ (the default) a reversed batch would be applied silently.

@unittest_pg_requeue@ drives @requeue_ops()@ on a real @PrimaryLogPG@: the two append cases fail on current main and pass with the fix.

Fix: walk the batch front to back when its ops are appended.

<pre>
orchestrator device ls [<host>...] [json|plain] [--refresh]                                                 List devices on a node
</pre>
but 'bin/ceph orchestrator device ls gnit json' results in
<pre>
RuntimeError: Host(s) 'json' not registered
</pre>
The help should show '[--format=json|plain]' because the previous position is an 'n=N' arg.

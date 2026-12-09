$SUBJ says it all, almost - The error is:

<pre>
admin:~ # ceph ping mon.node1
[errno 2] RADOS object not found (error calling ping_monitor)
</pre>

yet on the same host in the same environment, 

<pre>
admin:~ # ceph ping mon.*
</pre>

works fine and connects to mon.node1 (which is the only MON running)

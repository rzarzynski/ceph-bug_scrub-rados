With current syntax, something like
<pre>ceph auth caps client.cinder mon "allow rw"</pre>
will strip client.cinder of any non-monitor caps it may have.

We should instead only modify caps which are named on the command line, unless a flag is passed to preserve the old behavior.

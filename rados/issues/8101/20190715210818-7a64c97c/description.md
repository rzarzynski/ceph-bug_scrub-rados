Right now it's rather cumbersome to delete pools that have a cache tier.  Simply removing them doesn't work (as we intended):

<pre>
nhm@burnupiY:~$ sudo ceph -c /tmp/cbt/ceph/ceph.conf osd pool delete rados-bench-burnupiY-3 rados-bench-burnupiY-3 --yes-i-really-really-mean-it
Error EBUSY: pool 'rados-bench-burnupiY-3' includes tiers 11
nhm@burnupiY:~$ sudo ceph -c /tmp/cbt/ceph/ceph.conf osd pool delete rados-bench-burnupiY-3-cache rados-bench-burnupiY-3-cache --yes-i-really-really-mean-it
Error EBUSY: pool 'rados-bench-burnupiY-3-cache' is a tier of 'rados-bench-burnupiY-3'
</pre>

So you must go through a process of flushing the cache pool and removing the overlay as described here:

http://ceph.com/docs/master/dev/cache-pool/

This is a very time intensive operation though, especially if you're only purpose is to delete the base pool along with all associated data.  It would be useful if there was a mechanism to quickly delete the base pool and cache pool at the same time.

We had to run a ceph cluster with a damaged cephfs for a while that got deleted already. We suspect this was the culpit, but we experienced heavy growth on the
ceph-mon database. Our small 6 server cluster already has a 45 GB monstore.

<pre>
ceph-monstore-tool /var/lib/ceph/mon/ceph-server6/ dump-keys | awk '{print $1}' | uniq -c                                                                        
    147 auth
      2 config
     11 health
1546347 logm
      2 mkfs
      3 mon_sync
      7 monitor
      1 monitor_store
   2459 paxos
      ...                                                                                                    
</pre>

There seems to be no limit in place for the number of logm messages stored, nor seems there be a garbage collection mechanism. Partially, the monstore was growing so fast, that we feared
that the server runs out of storage just by logm spam.

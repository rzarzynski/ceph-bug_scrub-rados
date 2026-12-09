<pre>
[root@rook-ceph-operator-b996864dd-2gq2m /]# ceph config set osd.a log_to_file  true
[root@rook-ceph-operator-b996864dd-2gq2m /]# echo $?
0
</pre>

but

<pre>
[root@rook-ceph-operator-b996864dd-2gq2m /]# ceph config show osd.a
Error ENOENT: no config state for daemon osd.a
</pre>

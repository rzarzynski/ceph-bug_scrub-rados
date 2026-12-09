[root@s3-master-1 my-cluster]# ceph --show-config |grep fsid
fsid = 00000000-0000-0000-0000-000000000000
[root@s3-master-1 my-cluster]# ceph daemon /run/ceph/ceph-mon* config show |grep fsid
    "fsid": "00000000-0000-0000-0000-000000000000",
[root@s3-master-1 my-cluster]# head -2 /etc/ceph/ceph.conf 
[global]
fsid = 808053ccc7-0974-40f1-9cd5-54f0ec08a3c2
[root@s3-master-1 my-cluster]# ceph -v
ceph version 12.2.4 (52085d5249a80c5f5121a76d6288429f35e4e77b) luminous (stable)
[root@s3-master-1 my-cluster]#

<pre>
2017-06-20T18:16:03.097 INFO:tasks.ceph.osd.0:Started
...
2017-06-20T18:16:42.924 INFO:tasks.ceph.osd.0.smithi202.stderr:daemon-helper: command crashed with signal 9
</pre>
no core

osd log show successful mkfs finishing at 
<pre>
2017-06-20 18:15:26.222581 7fb0ad506c40 -1 created object store /var/lib/ceph/osd/ceph-0 for osd.0 fsid 6d5f37ab-680e-4909-877f-f53d1f982003
2017-06-20 18:15:26.222629 7fb0ad506c40 -1 auth: error reading file: /var/lib/ceph/osd/ceph-0/keyring: can't open /var/lib/ceph/osd/ceph-0/keyring: (2) No such file or directory
2017-06-20 18:15:26.222812 7fb0ad506c40 -1 created new key in keyring /var/lib/ceph/osd/ceph-0/keyring
</pre>

and nothing after that.

always xenial?  these 3 cases so far are:

/a/sage-2017-06-20_06:19:52-rados-wip-sage-testing-distro-basic-smithi/1304118
/a/sage-2017-06-20_16:21:45-rados-wip-sage-testing2-distro-basic-smithi/1305550
/a/sage-2017-06-20_16:21:45-rados-wip-sage-testing2-distro-basic-smithi/1305676

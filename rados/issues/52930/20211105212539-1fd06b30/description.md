As per doc[1] if we try to get quorum_status it fails with invalid command.
Is this no longer available in ceph 16.x?

----------------
# ceph --admin-daemon /var/run/ceph/ceph-mon.vm501.asok quorum_status
admin_socket: invalid command

[ceph: root@manager /]# ceph tell mon.vm503 quorum_status
Error EINVAL: invalid command
----------------


[1] https://docs.ceph.com/en/latest/rados/troubleshooting/troubleshooting-mon/

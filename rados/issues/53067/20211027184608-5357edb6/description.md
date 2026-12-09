Hello

When a rhel7 client mounts a cephfs share, it appears in `ceph features` as it was a jewel client, even if the min-compat-client was set to luminous

this should  either fail 

- if necessary features for the mount are not present, the mount should not happen
- display luminous in `ceph features` when the client is connected


kernel version: 3.10.0-1160
original report: https://lists.ceph.io/hyperkitty/list/ceph-users@ceph.io/thread/IALOR36MZ4BK3W44UKUWULHNHI5G3LRG/

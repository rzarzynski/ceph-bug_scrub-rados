/a/lflores-2026-08-22_04:40:49-rados-wip-lflores-testing-3-2026-08-21-2201-distro-default-smithi/504576
<pre>
2026-08-22T08:06:13.591 INFO:journalctl@ceph.mon.a.smithi053.stdout:Aug 22 08:06:13 smithi053 ceph-mon[32161]: purged_snaps scrub ok
2026-08-22T08:06:13.591 INFO:journalctl@ceph.mon.a.smithi053.stdout:Aug 22 08:06:13 smithi053 ceph-mon[32161]: from='client.? 172.21.15.53:0/4215532353' entity='client.admin' cmd={"prefix": "osd set", "key": "nodeep-scrub"} : dispatch
2026-08-22T08:06:13.591 INFO:journalctl@ceph.mon.a.smithi053.stdout:Aug 22 08:06:13 smithi053 ceph-mon[32161]: from='client.? 172.21.15.53:0/3749925738' entity='client.admin' cmd={"prefix": "osd ls"} : dispatch
2026-08-22T08:06:13.600 DEBUG:teuthology.orchestra.run.smithi125:> set -ex
2026-08-22T08:06:13.600 DEBUG:teuthology.orchestra.run.smithi125:> dd if=/etc/ceph/ceph.keyring of=/dev/stdout
2026-08-22T08:06:13.657 INFO:tasks.workunit:current keyring file:
[client.admin]
        key = AgC3Volqs4prAiAAPKAoUYN9x/D/XgMEYap+6HtWQQSsxH785h6Yg5gh4A8=

2026-08-22T08:06:13.658 DEBUG:teuthology.orchestra.run.smithi125:> sudo ceph-authtool /etc/ceph/ceph.keyring --import-keyring /etc/ceph/ceph.client.2.keyring
2026-08-22T08:06:13.658 INFO:journalctl@ceph.osd.11.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-11[55509]: 2026-08-22T08:06:13.416+0000 7f1be377b6c0 -1 received  signal: Hangup from /run/podman-init -- /usr/bin/ceph-osd -n osd.11 -f --setuser ceph --setgroup ceph --default-log-to-file=false --default-log-to-journald=true --default-log-to-stderr=false --osd-objectstore=bluestore  (PID: 1) UID: 0
2026-08-22T08:06:13.659 INFO:journalctl@ceph.mon.c.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-mon[34499]: pgmap v300: 11 pgs: 1 peering, 10 active+clean; 367 KiB data, 276 MiB used, 894 GiB / 894 GiB avail
2026-08-22T08:06:13.659 INFO:journalctl@ceph.mon.c.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-mon[34499]: purged_snaps scrub starts
2026-08-22T08:06:13.659 INFO:journalctl@ceph.mon.c.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-mon[34499]: purged_snaps scrub ok
2026-08-22T08:06:13.659 INFO:journalctl@ceph.mon.c.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-mon[34499]: from='client.? 172.21.15.53:0/4215532353' entity='client.admin' cmd={"prefix": "osd set", "key": "nodeep-scrub"} : dispatch 
2026-08-22T08:06:13.659 INFO:journalctl@ceph.mon.c.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-mon[34499]: from='client.? 172.21.15.53:0/3749925738' entity='client.admin' cmd={"prefix": "osd ls"} : dispatch
2026-08-22T08:06:13.681 DEBUG:teuthology.orchestra.run.smithi125:> sudo podman kill -s 1 ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-10
2026-08-22T08:06:13.699 INFO:teuthology.orchestra.run.smithi125.stderr:error reading file /etc/ceph/ceph.keyring
2026-08-22T08:06:13.701 DEBUG:teuthology.orchestra.run:got remote process result: 1
2026-08-22T08:06:13.702 INFO:tasks.workunit:Stopping ['cls/test_cls_rbd.sh'] on client.2...
2026-08-22T08:06:13.702 DEBUG:teuthology.orchestra.run.smithi125:> sudo rm -rf -- /home/ubuntu/cephtest/workunits.list.client.2 /home/ubuntu/cephtest/clone.client.2
2026-08-22T08:06:13.746 INFO:teuthology.orchestra.run.smithi125.stdout:ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-10
2026-08-22T08:06:13.791 INFO:teuthology.orchestra.run.smithi057.stderr:Inferring config /var/lib/ceph/40b358fa-9dff-11f1-8a42-d404e6e7d460/mon.b/config
2026-08-22T08:06:13.831 INFO:journalctl@ceph.osd.7.smithi057.stdout:Aug 22 08:06:13 smithi057 ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-7[55338]: 2026-08-22T08:06:13.577+0000 7feda75666c0 -1 received  signal: Hangup from /run/podman-init -- /usr/bin/ceph-osd -n osd.7 -f --setuser ceph --setgroup ceph --default-log-to-file=false --default-log-to-journald=true --default-log-to-stderr=false --osd-objectstore=bluestore  (PID: 1) UID: 0
2026-08-22T08:06:13.849 DEBUG:teuthology.orchestra.run.smithi053:> sudo podman kill -s 1 ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-3
2026-08-22T08:06:13.935 INFO:teuthology.orchestra.run.smithi053.stdout:ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-3
2026-08-22T08:06:14.020 INFO:journalctl@ceph.osd.10.smithi125.stdout:Aug 22 08:06:13 smithi125 ceph-40b358fa-9dff-11f1-8a42-d404e6e7d460-osd-10[49588]: 2026-08-22T08:06:13.745+0000 7f092208c6c0 -1 received  signal: Hangup from /run/podman-init -- /usr/bin/ceph-osd -n osd.10 -f --setuser ceph --setgroup ceph --default-log-to-file=false --default-log-to-journald=true --default-log-to-stderr=false --osd-objectstore=bluestore  (PID: 1) UID: 0
2026-08-22T08:06:14.022 ERROR:teuthology.run_tasks:Saw exception from tasks.
Traceback (most recent call last):
</pre>

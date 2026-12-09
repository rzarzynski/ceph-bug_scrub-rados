- https://pulpito.ceph.com/yuriw-2026-03-23_14:35:00-fs-wip-rocky10-branch-of-the-day-2026-03-22-1774160434-tentacle-distro-default-trial/117815/

This was seen in a fs suite test jobs with rocky10. From @./remote/trial195/log/ceph-mon.c.log.gz@:

<pre>
    -8> 2026-03-23T17:33:35.284+0000 7f319c5236c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] >> [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] conn(0x5589460c7800 msgr2=0x55894620f000 unknown :-1 s=STATE_NONE l=0).mark_down
    -7> 2026-03-23T17:33:35.284+0000 7f3194d146c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] reap_dead start
    -6> 2026-03-23T17:33:35.284+0000 7f3194d146c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] reap_dead start
    -5> 2026-03-23T17:33:35.284+0000 7f3194d146c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] reap_dead start
    -4> 2026-03-23T17:33:35.284+0000 7f3194d146c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] reap_dead start
    -3> 2026-03-23T17:33:35.284+0000 7f3194d146c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] reap_dead start
    -2> 2026-03-23T17:33:35.284+0000 7f3194d146c0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] reap_dead start
    -1> 2026-03-23T17:33:35.284+0000 7f319df80dc0  1 -- [v2:10.20.193.195:3301/0,v1:10.20.193.195:6790/0] shutdown_connections
     0> 2026-03-23T17:33:35.285+0000 7f319ad206c0 -1 *** Caught signal (Segmentation fault) **
 in thread 7f319ad206c0 thread_name:msgr-worker-2

 ceph version 20.2.0-836-g5b42e1f9 (5b42e1f9d53b242e1771a9a4a0ece415b5d0e99a) tentacle (stable - RelWithDebInfo)
 1: /lib64/libc.so.6(+0x41000) [0x7f319ec69000]
 2: [0x5589475fb1a8]
</pre>

That isn't the full backtrace. But there is a ceph-mon coredump: @./remote/trial195/coredump/1774287215.17713.core.gz@

<pre>
file 1774287215.17713.core
1774287215.17713.core: ELF 64-bit LSB core file, x86-64, version 1 (SYSV), SVR4-style, from 'ceph-mon -f --cluster ceph -i c', real uid: 0, effective uid: 0, real gid: 0, effective gid: 0, execfn: '/bin/ceph-mon', platform: 'x86_64'
</pre>

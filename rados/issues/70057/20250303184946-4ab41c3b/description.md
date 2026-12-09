/a/teuthology-2025-02-06_20:32:19-powercycle-main-distro-default-smithi/8119628 - coredump available
/a/teuthology-2025-02-06_20:32:19-powercycle-main-distro-default-smithi/8119642 - coredump available

<pre>
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr:*** Caught signal (Segmentation fault) **
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: in thread 7fe916f06640 thread_name:msgr-worker-0
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: ceph version 19.3.0-7392-gaaee9588 (aaee9588b91fd14295579e6185dd6dc895804165) squid (dev)
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: 1: /lib64/libc.so.6(+0x3ea60) [0x7fe920a3ea60]
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: 2: [0x56173a33e930]
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr:2025-02-18T03:24:53.965+0000 7fe916f06640 -1 *** Caught signal (Segmentation fault) **
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: in thread 7fe916f06640 thread_name:msgr-worker-0
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr:
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: ceph version 19.3.0-7392-gaaee9588 (aaee9588b91fd14295579e6185dd6dc895804165) squid (dev)
2025-02-18T03:24:53.967 INFO:tasks.ceph.mon.a.smithi043.stderr: 1: /lib64/libc.so.6(+0x3ea60) [0x7fe920a3ea60]
2025-02-18T03:24:53.968 INFO:tasks.ceph.mon.a.smithi043.stderr: 2: [0x56173a33e930]
2025-02-18T03:24:53.968 INFO:tasks.ceph.mon.a.smithi043.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
2025-02-18T03:24:53.968 INFO:tasks.ceph.mon.a.smithi043.stderr:
2025-02-18T03:24:53.989 INFO:tasks.ceph.mon.a.smithi043.stderr:     0> 2025-02-18T03:24:53.965+0000 7fe916f06640 -1 *** Caught signal (Segmentation fault) **
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr: in thread 7fe916f06640 thread_name:msgr-worker-0
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr:
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr: ceph version 19.3.0-7392-gaaee9588 (aaee9588b91fd14295579e6185dd6dc895804165) squid (dev)
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr: 1: /lib64/libc.so.6(+0x3ea60) [0x7fe920a3ea60]
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr: 2: [0x56173a33e930]
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
2025-02-18T03:24:53.990 INFO:tasks.ceph.mon.a.smithi043.stderr:
2025-02-18T03:24:54.005 INFO:tasks.ceph.mon.a.smithi043.stderr:   -26> 2025-02-18T03:24:53.965+0000 7fe916f06640 -1 *** Caught signal (Segmentation fault) **
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr: in thread 7fe916f06640 thread_name:msgr-worker-0
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr:
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr: ceph version 19.3.0-7392-gaaee9588 (aaee9588b91fd14295579e6185dd6dc895804165) squid (dev)
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr: 1: /lib64/libc.so.6(+0x3ea60) [0x7fe920a3ea60]
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr: 2: [0x56173a33e930]
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr: NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
2025-02-18T03:24:54.006 INFO:tasks.ceph.mon.a.smithi043.stderr:
</pre>

<pre>
   -10> 2025-02-18T03:24:53.965+0000 7fe916f06640  1 -- [v2:172.21.15.43:3300/0,v1:172.21.15.43:6789/0] >> v1:172.21.15.43:0/3191273343 conn(0x56173b6dc400 legacy=0x56173c0e5800 unknown :6789 s=STATE_CONNECTION_ESTABLISHED l=1).read_bulk peer close file descriptor 44
    -9> 2025-02-18T03:24:53.965+0000 7fe916f06640  1 -- [v2:172.21.15.43:3300/0,v1:172.21.15.43:6789/0] >> v1:172.21.15.43:0/3191273343 conn(0x56173b6dc400 legacy=0x56173c0e5800 unknown :6789 s=STATE_CONNECTION_ESTABLISHED l=1).read_until read failed
    -8> 2025-02-18T03:24:53.965+0000 7fe916f06640  1 --1- [v2:172.21.15.43:3300/0,v1:172.21.15.43:6789/0] >> v1:172.21.15.43:0/3191273343 conn(0x56173b6dc400 0x56173c0e5800 :6789 s=OPENED pgs=1 cs=1 l=1).handle_message read tag failed
    -7> 2025-02-18T03:24:53.965+0000 7fe916f06640  1 --1- [v2:172.21.15.43:3300/0,v1:172.21.15.43:6789/0] >> v1:172.21.15.43:0/3191273343 conn(0x56173b6dc400 0x56173c0e5800 :6789 s=OPENED pgs=1 cs=1 l=1).fault on lossy channel, failing
    -6> 2025-02-18T03:24:53.965+0000 7fe916f06640  1 -- [v2:172.21.15.43:3300/0,v1:172.21.15.43:6789/0] reap_dead start
...
     0> 2025-02-18T03:24:53.965+0000 7fe916f06640 -1 *** Caught signal (Segmentation fault) **
 in thread 7fe916f06640 thread_name:msgr-worker-0

 ceph version 19.3.0-7392-gaaee9588 (aaee9588b91fd14295579e6185dd6dc895804165) squid (dev)
 1: /lib64/libc.so.6(+0x3ea60) [0x7fe920a3ea60]
 2: [0x56173a33e930]
 NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.

</pre>

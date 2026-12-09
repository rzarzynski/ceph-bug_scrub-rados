failure reason: 
<pre>
failure_reason: '"2021-01-11 20:11:57.011650 osd.2 (osd.2) 1 : cluster [WRN] Monitor
  daemon marked osd.2 down, but it is still running" in cluster log'
</pre>

gdb traceback:
<pre>
2021-01-11T20:10:48.855 INFO:tasks.workunit.client.0.smithi026.stderr:Program terminated with signal SIGABRT, Aborted.
2021-01-11T20:10:48.856 INFO:tasks.workunit.client.0.smithi026.stderr:#0  raise (sig=<optimized out>) at ../sysdeps/unix/sysv/linux/raise.c:51
2021-01-11T20:10:48.856 INFO:tasks.workunit.client.0.smithi026.stderr:[Current thread is 1 (Thread 0x7f1ee902ac00 (LWP 10980))]
2021-01-11T20:10:48.856 INFO:tasks.workunit.client.0.smithi026.stderr:(gdb)  .*terminated.*signal 6.*
</pre>

<pre>
2021-01-11T20:10:41.116 INFO:tasks.ceph.osd.1.smithi026.stderr: ceph version 14.2.16-149-ga45d03d (a45d03d1f4274e5799c8f24743ee4f16aa657dff) nautilus (stable)
2021-01-11T20:10:41.117 INFO:tasks.ceph.osd.1.smithi026.stderr: 1: (()+0x12980) [0x7f90a22e8980]
2021-01-11T20:10:41.117 INFO:tasks.ceph.osd.1.smithi026.stderr: 2: (pthread_cond_wait()+0x243) [0x7f90a22e3ad3]
2021-01-11T20:10:41.117 INFO:tasks.ceph.osd.1.smithi026.stderr: 3: (SimpleMessenger::wait()+0x3ef) [0x55830194631f]
2021-01-11T20:10:41.117 INFO:tasks.ceph.osd.1.smithi026.stderr: 4: (main()+0x5310) [0x5583010de1a0]
2021-01-11T20:10:41.118 INFO:tasks.ceph.osd.1.smithi026.stderr: 5: (__libc_start_main()+0xe7) [0x7f90a0f7dbf7]
2021-01-11T20:10:41.118 INFO:tasks.ceph.osd.1.smithi026.stderr: 6: (_start()+0x2a) [0x55830110fc1a]
2021-01-11T20:10:41.119 INFO:tasks.workunit.client.0.smithi026.stderr:+ sleep 5
</pre>

no core dump collected. 
on rerun was not able to reproduce the issue.

http://qa-proxy.ceph.com/teuthology/yuriw-2021-01-08_21:07:06-rados-wip-yuri8-testing-2021-01-08-0939-nautilus-distro-basic-smithi/5766842/teuthology.log

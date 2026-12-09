<pre>
background_exec.ubuntu@smithi070.front.sepia.ceph.com.smithi070.stderr:failed to flush /smithi04321388-9775: (2) No such file or directory
</pre>

<pre>
r is -2 while deleting 9960 and present is 1
</pre>

<pre>
2021-01-04T20:28:44.881 INFO:tasks.rados.rados.0.smithi043.stderr: 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<ch
2021-01-04T20:28:44.881 INFO:tasks.rados.rados.0.smithi043.stderr: 2: (DeleteOp::_begin()+0x519) [0x55c6cb07a129]
2021-01-04T20:28:44.881 INFO:tasks.rados.rados.0.smithi043.stderr: 3: (RadosTestContext::loop(TestOpGenerator*)+0x2cf) [0x55c6cb06059f]
2021-01-04T20:28:44.881 INFO:tasks.rados.rados.0.smithi043.stderr: 4: (main()+0x1001) [0x55c6cb05cad1]
2021-01-04T20:28:44.881 INFO:tasks.rados.rados.0.smithi043.stderr: 5: (__libc_start_main()+0xf3) [0x7f75a2c1c7b3]
2021-01-04T20:28:44.882 INFO:tasks.rados.rados.0.smithi043.stderr: 6: (_start()+0x2e) [0x55c6cb05d5ce]
</pre>

failing command:
<pre>
teuthology.exceptions.CommandCrashedError: Command crashed: 'CEPH_CLIENT_ID=0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage ceph_test_rados --max-ops 4
2021-01-04T20:28:45.832 ERROR:teuthology.run_tasks:Manager failed: rados
</pre>
/ceph/teuthology-archive/yuriw-2021-01-04_18:28:05-rados-wip-yuri2-testing-2021-01-04-0837-octopus-distro-basic-smithi/5754155/teuthology.log
test batch: https://trello.com/c/Fk0Aj3z8/1096-wip-yuri2-testing-2021-01-04-0837-octopus

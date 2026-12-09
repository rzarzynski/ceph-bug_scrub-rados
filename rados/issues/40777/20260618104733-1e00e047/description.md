I created the ceph cluster by the rook(https://github.com/rook/rook), and ceph version is 12.2.7 stable.
After I reboot the host, 1 of 3 monitors hit the assert:
<pre>
ceph version 12.2.7 (3ec878d1e53e1aeb47a9f619c49d9e7c0aa384d5) luminous (stable)
1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x110) [0x7f4bf21c3160
2: (AuthMonitor::update_from_paxos(bool*)+0x159d) [0x7f4bf1fd50fd]
3: (PaxosService::refresh(bool*)+0x1ae) [0x7f4bf20a0d7e]
4: (Monitor::refresh_from_paxos(bool*)+0x19b) [0x7f4bf1f6a57b]
5: (Monitor::init_paxos()+0x115) [0x7f4bf1f6a9c5]
6: (Monitor::preinit()+0x9c6) [0x7f4bf1f6b3e6]
7: (main()+0x4012) [0x7f4bf1e9b042]
8: (__libc_start_main()+0xf5) [0x7f4bee24c445]
9: (()+0x3afd5e) [0x7f4bf1f3fd5e]
NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
</pre>

Just found some similar but very old issues, and the fix are in the code already.

/a/skanta-2026-12-01_06:05:47-rados-wip-bharath3-testing-20261127.055027-main-distro-default-trial/810994

rados/test.sh failed because the list_parallel test (ceph_test_rados_list_parallel) aborted. All 16 runnables printed "shutting down", then the process aborted and dumped core:
  <pre>
  list_parallel: process_16_[30718]: shutting down.
  list_parallel: terminate called after throwing an instance of 'std::out_of_range'
  list_parallel:   what():  map::at
  bash: line 1: 29504 Aborted                 (core dumped) ceph_test_rados_list_parallel ...
  </pre>
  Expected: the test exits 0 and prints "******* SUCCESS **********".

  Client log of the aborted process (remote/trial144/log/ceph-client.admin.29504.log.gz, excerpt, thread ids removed). The pool delete succeeded, the mon session to mon.b was reset, the client reconnected to mon.f and received a config message and osdmap 23. The 
  log ends there:
  <pre>
  2026-12-01T13:09:01.521 <== mon.2 v1:10.20.193.20:6790/0 9 ==== pool_op_reply(tid 1 (0) Success v23)
  2026-12-01T13:09:01.522 monclient: ms_handle_reset current mon v1:10.20.193.20:6790/0
  2026-12-01T13:09:01.524 monclient: found mon.f
  2026-12-01T13:09:01.525 <== mon.1 v1:10.20.193.144:6789/0 4 ==== config(0 keys)
  2026-12-01T13:09:01.526 client.5132.objecter dump_active .. 0 homeless
  </pre>
  Core file: remote/trial144/coredump/1796130541.29504.core

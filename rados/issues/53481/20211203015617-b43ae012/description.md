(gdb) info thr
  Id   Target Id                                            Frame
* 1    Thread 0xfffc1ba26100 (LWP 678309) "ceph-osd"        0x0000fffc1c55da8c in pthread_cond_wait@@GLIBC_2.17 () from target:/lib64/libpthread.so.0
  2    Thread 0xfffc1b7db680 (LWP 678310) "log"             0x0000fffc1c55da8c in pthread_cond_wait@@GLIBC_2.17 () from target:/lib64/libpthread.so.0
  3    Thread 0xfffc1af6b680 (LWP 678311) "io_context_pool" 0x0000fffc1c55da8c in pthread_cond_wait@@GLIBC_2.17 () from target:/lib64/libpthread.so.0
  4    Thread 0xfffc1a75b680 (LWP 678312) "ceph-osd"        0x0000fffc1c55da8c in pthread_cond_wait@@GLIBC_2.17 () from target:/lib64/libpthread.so.0
  5    Thread 0xfffc199db680 (LWP 678313) "eal-intr-thread" 0x0000fffc1bd61900 in epoll_pwait () from target:/lib64/libc.so.6
  6    Thread 0xfffc191cb680 (LWP 678471) "lcore-worker-89" 0x0000fffc1c390dcc in rte_eal_wait_lcore () from target:/lib64/librte_eal.so.21
  7    Thread 0xfffc189bb680 (LWP 678472) "lcore-worker-90" 0x0000fffc1c561538 in read () from target:/lib64/libpthread.so.0
  8    Thread 0xfffc181ab680 (LWP 678473) "lcore-worker-91" 0x0000fffc1c561538 in read () from target:/lib64/libpthread.so.0
  9    Thread 0xfffc1799b680 (LWP 678500) "ceph-osd"        0x0000fffc1c5616a0 in accept () from target:/lib64/libpthread.so.0
(gdb) t 5
[Switching to thread 5 (Thread 0xfffc199db680 (LWP 678313))]
#0  0x0000fffc1bd61900 in epoll_pwait () from target:/lib64/libc.so.6
(gdb) bt
#0  0x0000fffc1bd61900 in epoll_pwait () from target:/lib64/libc.so.6
#1  0x0000fffc1c3ab774 in eal_intr_thread_main () from target:/lib64/librte_eal.so.21
#2  0x0000fffc1c557800 in start_thread () from target:/lib64/libpthread.so.0
#3  0x0000fffc1bd617dc in thread_start () from target:/lib64/libc.so.6
(gdb) t 6
[Switching to thread 6 (Thread 0xfffc191cb680 (LWP 678471))]
#0  0x0000fffc1c390dcc in rte_eal_wait_lcore () from target:/lib64/librte_eal.so.21
(gdb) bt
#0  0x0000fffc1c390dcc in rte_eal_wait_lcore () from target:/lib64/librte_eal.so.21
#1  0x0000fffc1c390fa8 in rte_eal_mp_wait_lcore () from target:/lib64/librte_eal.so.21
#2  0x0000fffc1c3a59fc in rte_service_finalize () from target:/lib64/librte_eal.so.21
#3  0x0000fffc1c3a7bc8 in rte_eal_cleanup () from target:/lib64/librte_eal.so.21
#4  0x0000fffc1c38cf54 in rte_exit () from target:/lib64/librte_eal.so.21
#5  0x0000aaacdb26c3ac in DPDKDevice::DPDKDevice (enable_fc=<optimized out>, use_lro=<optimized out>, num_queues=<optimized out>, port_idx=0 '\000', c=<optimized out>,
    this=0xaaace6a41440) at /home/rpmbuild/BUILD/ceph-16.2.6/src/msg/async/dpdk/DPDK.h:850
#6  create_dpdk_net_device (cct=<optimized out>, cores=<optimized out>, port_idx=0 '\000', use_lro=<optimized out>, enable_fc=<optimized out>)
    at /home/rpmbuild/BUILD/ceph-16.2.6/src/msg/async/dpdk/DPDK.cc:1404
#7  0x0000aaacdb2411ac in DPDKWorker::initialize (this=0xaaace6961340) at /home/rpmbuild/BUILD/ceph-16.2.6/src/common/config_proxy.h:120
#8  0x0000aaacdad4d9cc in NetworkStack::<lambda()>::operator() (__closure=0xaaace6860140, __closure=0xaaace6860140) at /home/rpmbuild/BUILD/ceph-16.2.6/src/msg/async/Stack.cc:52
#9  std::_Function_handler<void(), NetworkStack::add_thread(unsigned int)::<lambda()> >::_M_invoke(const std::_Any_data &) (__functor=...) at /usr/include/c++/8/bits/std_function.h:297
#10 0x0000aaacdb23e158 in std::function<void ()>::operator()() const (this=<optimized out>) at /usr/include/c++/8/bits/std_function.h:682
#11 dpdk_thread_adaptor (f=<optimized out>) at /home/rpmbuild/BUILD/ceph-16.2.6/src/msg/async/dpdk/DPDKStack.cc:66
#12 0x0000fffc1c3b2544 in eal_thread_loop () from target:/lib64/librte_eal.so.21
#13 0x0000fffc1c557800 in start_thread () from target:/lib64/libpthread.so.0
#14 0x0000fffc1bd617dc in thread_start () from target:/lib64/libc.so.6

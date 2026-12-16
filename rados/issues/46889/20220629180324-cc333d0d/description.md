<pre><code class="c">
  171 Aug 10 19:39:49 lxbceph1 systemd-coredump[28675]: Process 1257 (tcmu-runner) of user 0 dumped core.
  172 
  173                                                   Stack trace of thread 28671:
  174                                                   #0  0x00007ff7a7b0bbf4 _ZN8librados7v14_2_011RadosClient28service_daemon_update_statusEOSt3mapINSt7__cxx1112basic_str      ingIcSt11char_traitsIcESaIcEEES8_St4lessIS8_ESaISt4pairIKS8_S8_EEE (librados.so.2)
  175                                                   #1  0x00007ff7a7ab780e rados_service_update_status (librados.so.2)
  176                                                   #2  0x00007ff7a85863ce tcmu_rbd_service_status_update (handler_rbd.so)
  177                                                   #3  0x00007ff7a858644c tcmu_rbd_report_event (handler_rbd.so)
  178                                                   #4  0x000000000040e21d __tcmu_report_event (tcmu-runner)
  179                                                   #5  0x0000000000408403 tcmur_work_fn (tcmu-runner)
  180                                                   #6  0x00007ff7ae8532de start_thread (libpthread.so.0)
  181                                                   #7  0x00007ff7ad942e83 __clone (libc.so.6)
  182 
  183                                                   Stack trace of thread 1391:
  184                                                   #0  0x00007ff7ae85948c pthread_cond_wait@@GLIBC_2.3.2 (libpthread.so.0)
  185                                                   #1  0x00007ff7af393fa3 log_thread_start (libtcmu.so.2)
  186                                                   #2  0x00007ff7ae8532de start_thread (libpthread.so.0)
  187                                                   #3  0x00007ff7ad942e83 __clone (libc.so.6)
  188 
  189                                                   Stack trace of thread 3687:
  190                                                   #0  0x00007ff7ad938016 ppoll (libc.so.6)
  191                                                   #1  0x0000000000414656 tcmur_cmdproc_thread (tcmu-runner)
  192                                                   #2  0x00007ff7ae8532de start_thread (libpthread.so.0)
  193                                                   #3  0x00007ff7ad942e83 __clone (libc.so.6)
  194                                                   
  195                                                   Stack trace of thread 28672:
  196                                                   #0  0x00007ff7ad90f238 __nanosleep (libc.so.6)
  197                                                   #1  0x00007ff7ad90f13e sleep (libc.so.6)
  198                                                   #2  0x000000000040e1fc __tcmu_report_event (tcmu-runner)
  199                                                   #3  0x0000000000408403 tcmur_work_fn (tcmu-runner)
  200                                                   #4  0x00007ff7ae8532de start_thread (libpthread.so.0)
  201                                                   #5  0x00007ff7ad942e83 __clone (libc.so.6)
  202                                                   
  203                                                   Stack trace of thread 28673:
  204                                                   #0  0x00007ff7ae057d10 _ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEE9_M_appendEPKcm (libtcmalloc.so.4)
  205                                                   #1  0x00007ff7ab4d699a _ZNKSt7__cxx117collateIcE12do_transformEPKcS3_ (libstdc++.so.6)
  206                                                   #2  0x00007ff79ef6cb67 _ZNSt8__detail15_BracketMatcherINSt7__cxx1112regex_traitsIcEELb0ELb0EE8_M_readyEv (libceph-com      mon.so.2)
  207                                                   #3  0x00007ff79ef6d297 _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEE25_M_insert_bracket_matcherILb0ELb0EEEv      b (libceph-common.so.2)
  208                                                   #4  0x00007ff79ef714db _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEE21_M_bracket_expressionEv (libceph-comm      on.so.2)
  209                                                   #5  0x00007ff79ef715ba _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEE7_M_atomEv (libceph-common.so.2)
  210                                                   #6  0x00007ff79ef71b98 _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEE14_M_alternativeEv (libceph-common.so.2      )
  211                                                   #7  0x00007ff79ef71ae2 _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEE14_M_alternativeEv (libceph-common.so.2      )
  212                                                   #8  0x00007ff79ef71e10 _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEE14_M_disjunctionEv (libceph-common.so.2      )
  213                                                   #9  0x00007ff79ef72428 _ZNSt8__detail9_CompilerINSt7__cxx1112regex_traitsIcEEEC1EPKcS6_RKSt6localeNSt15regex_constant      s18syntax_option_typeE (libceph-common.so.2)
  214                                                   #10 0x00007ff79f05b1fb _ZNSt8__detail13__compile_nfaINSt7__cxx1112regex_traitsIcEEPKcEENSt9enable_ifIXsrNS_27__is_con      tiguous_normal_iterIT0_EE5valueESt10shared_ptrIKNS_4_NFAIT_EEEE4typeES8_S8_RKNSC_11locale_typeENSt15regex_constants18syntax_option_typeE (libceph-common.so.2)
  215                                                   #11 0x00007ff79f052628 _ZNSt17_Function_handlerIFiPNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEES6_EZL15get_rb      d_optionsvEUlS6_S6_E0_E9_M_invokeERKSt9_Any_dataOS6_SD_ (libceph-common.so.2)
  216                                                   #12 0x00007ff79eff9f76 _ZNK6Option12pre_validateEPNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEES6_ (libceph-co      mmon.so.2)
  217                                                   #13 0x00007ff79efd3792 _ZN11md_config_tC1ER12ConfigValuesRK13ConfigTrackerb (libceph-common.so.2)
  218                                                   #14 0x00007ff79ef95d29 _ZN4ceph6common11CephContextC1Ej18code_environment_ti (libceph-common.so.2)
  219                                                   #15 0x00007ff79efba778 _Z14common_preinitRK18CephInitParameters18code_environment_ti (libceph-common.so.2)
  220                                                   #16 0x00007ff7a7ac9840 _ZL16rados_create_cctPKcP18CephInitParameters (librados.so.2)
  221                                                   #17 0x00007ff7a7ac9d98 rados_create (librados.so.2)
  222                                                   #18 0x00007ff7a85872f6 tcmu_rbd_image_open (handler_rbd.so)
  223                                                   #19 0x00007ff7a85884c3 tcmu_rbd_open (handler_rbd.so)
  224                                                   #20 0x000000000040dfe0 __tcmu_reopen_dev (tcmu-runner)
  225                                                   #21 0x000000000040e103 tcmu_reopen_dev (tcmu-runner)
  226                                                   #22 0x000000000040e8cf tcmu_acquire_dev_lock (tcmu-runner)
  227                                                   #23 0x0000000000410dc9 alua_event_work_fn (tcmu-runner)
  228                                                   #24 0x0000000000408403 tcmur_work_fn (tcmu-runner)
  229                                                   #25 0x00007ff7ae8532de start_thread (libpthread.so.0)
  230                                                   #26 0x00007ff7ad942e83 __clone (libc.so.6)
  231                                                   
  232                                                   Stack trace of thread 1257:
  233                                                   #0  0x00007ff7ad937f21 __poll (libc.so.6)
  234                                                   #1  0x00007ff7aeab89b6 g_main_context_iterate.isra.21 (libglib-2.0.so.0)
  235                                                   #2  0x00007ff7aeab8d72 g_main_loop_run (libglib-2.0.so.0)
  236                                                   #3  0x0000000000415a17 main (tcmu-runner)
  237                                                   #4  0x00007ff7ad86a6a3 __libc_start_main (libc.so.6)
  238                                                   #5  0x00000000004081ce _start (tcmu-runner)
  239                                                   
  240                                                   Stack trace of thread 1485:
  241                                                   #0  0x00007ff7ae85cb94 read (libpthread.so.0)
  242                                                   #1  0x00007ff7af3953fb dyn_config_start (libtcmu.so.2)
  243                                                   #2  0x00007ff7ae8532de start_thread (libpthread.so.0)
  244                                                   #3  0x00007ff7ad942e83 __clone (libc.so.6)
  245                                                   
  246                                                   Stack trace of thread 1486:
  247                                                   #0  0x00007ff7ad937f21 __poll (libc.so.6)
  248                                                   #1  0x00007ff7aeab89b6 g_main_context_iterate.isra.21 (libglib-2.0.so.0)
  249                                                   #2  0x00007ff7aeab8ae0 g_main_context_iteration (libglib-2.0.so.0)
  250                                                   #3  0x00007ff7aeab8b31 glib_worker_main (libglib-2.0.so.0)
  251                                                   #4  0x00007ff7aeae0d4a g_thread_proxy (libglib-2.0.so.0)
  252                                                   #5  0x00007ff7ae8532de start_thread (libpthread.so.0)
  253                                                   #6  0x00007ff7ad942e83 __clone (libc.so.6)
  254                                                   
  255                                                   Stack trace of thread 1488:
  256                                                   #0  0x00007ff7ad937f21 __poll (libc.so.6)
  257                                                   #1  0x00007ff7aeab89b6 g_main_context_iterate.isra.21 (libglib-2.0.so.0)
  258                                                   #2  0x00007ff7aeab8d72 g_main_loop_run (libglib-2.0.so.0)
  259                                                   #3  0x00007ff7af0ae55a gdbus_shared_thread_func (libgio-2.0.so.0)
  260                                                   #4  0x00007ff7aeae0d4a g_thread_proxy (libglib-2.0.so.0)
  261                                                   #5  0x00007ff7ae8532de start_thread (libpthread.so.0)
  262                                                   #6  0x00007ff7ad942e83 __clone (libc.so.6)
  263 Aug 10 19:39:47 lxbceph1 systemd[1]: tcmu-runner.service: Failed with result 'signal'.
  264 Aug 10 19:39:47 lxbceph1 systemd[1]: tcmu-runner.service: Main process exited, code=killed, status=11/SEGV
  265 Aug 10 19:39:46 lxbceph1 systemd[1]: Started Process Core Dump (PID 28674/UID 0).
  266 Aug 10 19:39:46 lxbceph1 systemd[1]: Created slice system-systemd\x2dcoredump.slice.
  267 Aug 10 19:39:46 lxbceph1 kernel: Code: e8 a1 ff f8 ff e8 dc fc f8 ff f3 0f 1e fa 49 89 c7 e9 70 64 f9 ff f3 0f 1e fa 49 89 c7 e9 75 64 f9 ff 0f 1f 40 00 f3 0f 1e fa <8      3> 7f 40 02 75 16 48 81 c7 70 07 00 00 e9 8a fb f8 ff 66 2e 0f 1f
  268 Aug 10 19:39:46 lxbceph1 kernel: ework-thread[28671]: segfault at 40 ip 00007ff7a7b0bbf4 sp 00007ff79181c9b8 error 4 in librados.so.2.0.0[7ff7a7a69000+155000]  
  269 Aug 10 19:39:45 lxbceph1 tcmu-runner[1257]: alua_implicit_transition:571 rbd/data.block1: Starting lock acquisition operation.
  270 Aug 10 19:39:45 lxbceph1 tcmu-runner[1257]: tcmu_notify_lock_lost:279 rbd/data.block1: Async lock drop. Old state 0
  271 Aug 10 19:39:45 lxbceph1 tcmu-runner[1257]: tcmu_notify_lock_lost:279 rbd/data.block1: Async lock drop. Old state 1
</code></pre>

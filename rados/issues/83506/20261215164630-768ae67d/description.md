/a/skanta-2026-11-22_04:19:22-rados-wip-bharath34-testing-20261121.051311-main-distro-default-trial/780946

<pre>
2026-11-22T04:52:00.646 INFO:tasks.workunit.client.0.trial109.stdout:g++ -std=c++20 -Wno-unused-parameter -Wall -Wextra -Werror -g   -o hello_world_cpp hello_world.cc -lrados -lradosstriper
2026-11-22T04:52:01.054 INFO:tasks.workunit.client.0.trial109.stderr:/usr/bin/x86_64-linux-gnu-ld.bfd: /usr/lib/gcc/x86_64-linux-gnu/11/../../../../lib/librados.so: undefined reference to `std::ios_base_library_init()@GLIBCXX_3.4.32'
2026-11-22T04:52:01.055 INFO:tasks.workunit.client.0.trial109.stderr:/usr/bin/x86_64-linux-gnu-ld.bfd: /usr/lib/gcc/x86_64-linux-gnu/11/../../../../lib/librados.so: undefined reference to `__cxa_call_terminate@CXXABI_1.3.15'
2026-11-22T04:52:01.055 INFO:tasks.workunit.client.0.trial109.stderr:/usr/bin/x86_64-linux-gnu-ld.bfd: /usr/lib/gcc/x86_64-linux-gnu/11/../../../../lib/librados.so: undefined reference to `std::condition_variable::wait(std::unique_lock<std::mutex>&)@GLIBCXX_3.4.30'
2026-11-22T04:52:01.056 INFO:tasks.workunit.client.0.trial109.stderr:/usr/bin/x86_64-linux-gnu-ld.bfd: /usr/lib/gcc/x86_64-linux-gnu/11/../../../../lib/librados.so: undefined reference to `std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >::_M_replace_col>
2026-11-22T04:52:01.059 INFO:tasks.workunit.client.0.trial109.stderr:collect2: error: ld returned 1 exit status
2026-11-22T04:52:01.060 INFO:tasks.workunit.client.0.trial109.stderr:make: *** [Makefile:29: hello_world_cpp] Error 1

</pre>

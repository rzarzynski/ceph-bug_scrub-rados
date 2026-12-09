<pre>
$ g++ --version
g++ (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
$ ninja common-msg-objs                                                                                                                                                                          
[1/1] Building CXX object src/msg/CMakeFiles/common-msg-objs.dir/async/Event.cc.o                                                                                                                                                           
FAILED: src/msg/CMakeFiles/common-msg-objs.dir/async/Event.cc.o                                                                                                                                                                             
/usr/bin/ccache /usr/bin/g++ -DBOOST_ASIO_DISABLE_THREAD_KEYWORD_EXTENSION -DBOOST_ASIO_HAS_IO_URING -DBOOST_ASIO_NO_TS_EXECUTORS -DHAVE_CONFIG_H -D_FILE_OFFSET_BITS=64 -D_GNU_SOURCE -D_REENTRANT -D_THREAD_SAFE -D__CEPH__ -D__STDC_FORMA
T_MACROS -D__linux__ -I/home/bhubbard/working/src/ceph/build/src/include -I/home/bhubbard/working/src/ceph/src -isystem /home/bhubbard/working/src/ceph/build/boost/include -isystem /home/bhubbard/working/src/ceph/build/include -isystem 
/home/bhubbard/working/src/ceph/src/jaegertracing/opentelemetry-cpp/api/include -isystem /home/bhubbard/working/src/ceph/src/jaegertracing/opentelemetry-cpp/exporters/jaeger/include -isystem /home/bhubbard/working/src/ceph/src/jaegertra
cing/opentelemetry-cpp/ext/include -isystem /home/bhubbard/working/src/ceph/src/jaegertracing/opentelemetry-cpp/sdk/include -isystem /home/bhubbard/working/src/ceph/src/xxHash -isystem /home/bhubbard/working/src/ceph/src/fmt/include -Og
 -Werror -std=c++23 -fPIC -fno-builtin-malloc -fno-builtin-calloc -fno-builtin-realloc -fno-builtin-free -Wall -fno-strict-aliasing -fsigned-char -Wtype-limits -Wignored-qualifiers -Wpointer-arith -Werror=format-security -Winit-self -Wn
o-unknown-pragmas -Wnon-virtual-dtor -Wno-ignored-qualifiers -ftemplate-depth-1024 -DBOOST_ALLOW_DEPRECATED_HEADERS -Wpessimizing-move -Wredundant-move -Wstrict-null-sentinel -Woverloaded-virtual -DCEPH_DEBUG_MUTEX -fstack-protector-str
ong -D_GLIBCXX_ASSERTIONS -fdiagnostics-color=auto -MD -MT src/msg/CMakeFiles/common-msg-objs.dir/async/Event.cc.o -MF src/msg/CMakeFiles/common-msg-objs.dir/async/Event.cc.o.d -o src/msg/CMakeFiles/common-msg-objs.dir/async/Event.cc.o 
-c /home/bhubbard/working/src/ceph/src/msg/async/Event.cc                                                                                                                                                                                   
/home/bhubbard/working/src/ceph/src/msg/async/Event.cc: In member function ‘virtual void C_handle_notify::do_request(uint64_t)’:                                                                                                            
/home/bhubbard/working/src/ceph/src/msg/async/Event.cc:58:9: error: ignoring return value of ‘ssize_t read(int, void*, size_t)’ declared with attribute ‘warn_unused_result’ [-Werror=unused-result]                                        
   58 |     read(fd_or_id, &value, sizeof(value));                                                                                                                                                                                          
      |     ~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~                                                                                                                                                                                           
cc1plus: all warnings being treated as errors                                                                                                                                                                                               
ninja: build stopped: subcommand failed. 
</pre>

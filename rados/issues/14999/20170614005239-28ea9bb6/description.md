The following program wil hang indefinitely. 

When the main thread exits, two pthreads will keep running, I believe these pthread are spawned by the LTTng-UST tracing framework.

<pre>
#include <stdio.h>
#include <pthread.h>
#include <rados/librados.h>

int main(int argc, char **argv) {
    printf("%lu\n", (uintptr_t) rados_connect);

    pthread_exit(NULL);

}
</pre>

Linked libraries:
<pre>
$ ldd /usr/lib/librados.so.2
    linux-vdso.so.1 =>  (0x00007fff12df9000)
    libboost_thread.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_thread.so.1.54.0 (0x00007f85587a6000)
    liblttng-ust.so.0 => /usr/lib/x86_64-linux-gnu/liblttng-ust.so.0 (0x00007f855855c000)
       .......
</pre>

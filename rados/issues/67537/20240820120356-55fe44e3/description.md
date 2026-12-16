h1. *what is the problem?*

src code file path src/libradosstriper/RadosStriperImpl.cc
<pre><code class="cpp">
int libradosstriper::RadosStriperImpl::aio_write_in_open_object(const std::string& soid,
								librados::AioCompletionImpl *c,
								const ceph_file_layout& layout,
								const std::string& lockCookie,
								const bufferlist& bl,
								size_t len,
								uint64_t off) {
  // create a completion object to be passed to the callbacks of the multicompletion
  // we need 3 references as striper_write_aio_req_complete will release two and
  // striper_write_aio_req_safe will release one
  WriteCompletionData *cdata = new WriteCompletionData(this, soid, lockCookie, c, 3);
  cdata->get(); // local ref
  m_ioCtxImpl->get();
  c->io = m_ioCtxImpl;
  // create a completion object for the unlocking of the striped object at the end of the write
  librados::AioCompletion *unlock_completion =
    librados::Rados::aio_create_completion(cdata, rados_write_aio_unlock_complete, 0);
  cdata->m_unlockCompletion = unlock_completion;
  // create the multicompletion that will handle the write completion
  libradosstriper::MultiAioCompletionImplPtr nc{
    new libradosstriper::MultiAioCompletionImpl, false};
  nc->set_complete_callback(cdata, striper_write_aio_req_complete);
  nc->set_safe_callback(cdata, striper_write_aio_req_safe);
  // internal asynchronous API
  int rc = internal_aio_write(soid, nc, bl, len, off, layout);
  cdata->put();
  return rc;
}
</code></pre>

Every time the aio_write_in_open_object() method is called using the same RadosStriper instance, the m_ioCtxImpl->get() code is executed, which increases the reference count of ioctximpl. However, the code does not seem to call m_ioCtxImpl->put() to decrease the reference count. In our use case, this leads to a leak of m_ioCtxImpl

h1. How to reproduce

client code， the code will upload a file to pool with librados striper aio write api.
<pre><code class="cpp">
#include "rados/librados.hpp"
#include "radosstriper/libradosstriper.hpp"
#include <iostream>
#include <string>
#include <cstdlib>


int main(int argc, char *argv[]) {
    if (argc != 6) {
        std::cout << "Please put in correct params\n" <<
                  "Stripe Count:\n" <<
                  "Object Size:\n" <<
                  "File Name:\n" <<
                  "Object Name:\n"
                  "Pool Name:" << std::endl;
        return EXIT_FAILURE;
    }
    uint32_t strip_count = std::stoi(argv[1]);
    uint32_t obj_size = std::stoi(argv[2]);
    std::string fname = argv[3];
    std::string obj_name = argv[4];
    std::string pool_name = argv[5];
    int ret = 0;
    librados::IoCtx io_ctx;
    librados::Rados cluster;
    libradosstriper::RadosStriper *rs = new libradosstriper::RadosStriper;

    // make sure the keyring file is in /etc/ceph/ and is world readable
    ret = cluster.init2("client.admin", "ceph", 0);
    if (ret < 0) {
        std::cerr << "Couldn't init cluster " << ret << std::endl;
        return EXIT_FAILURE;
    }

    // make sure ceph.conf is in /etc/ceph/ and is world readable
    ret = cluster.conf_read_file("/etc/ceph/ceph.conf");
    if (ret < 0) {
        std::cerr << "Couldn't read conf file " << ret << std::endl;
        return EXIT_FAILURE;
    }
    ret = cluster.connect();
    if (ret < 0) {
        std::cerr << "Couldn't connect to cluster " << ret << std::endl;
        return EXIT_FAILURE;
    } else {
        std::cout << "Connected to Cluster" << std::endl;
    }

    ret = cluster.ioctx_create(pool_name.c_str(), io_ctx);

    if (ret < 0) {
        std::cerr << "Couldn't Create IO_CTX" << ret << std::endl;
        return EXIT_FAILURE;
    }
    ret = libradosstriper::RadosStriper::striper_create(io_ctx, rs);
    if (ret < 0) {
        std::cerr << "Couldn't Create RadosStriper" << ret << std::endl;
        delete rs;
        return EXIT_FAILURE;
    }
    uint64_t alignment = 0;
    ret = io_ctx.pool_required_alignment2(&alignment);
    if (ret < 0) {
        std::cerr << "IO_CTX didn't give alignment " << ret
                  << "\n Is this an erasure coded pool? " << std::endl;

        delete rs;
        io_ctx.close();
        cluster.shutdown();
        return EXIT_FAILURE;
    }
    std::cout << "Pool alignment: " << alignment << std::endl;
    rs->set_object_layout_stripe_unit(alignment);
    // how many objects are we striping across?
    rs->set_object_layout_stripe_count(strip_count);
    // how big should each object be?
    rs->set_object_layout_object_size(obj_size);

    std::string err = "no_err";
    librados::bufferlist bl;
    bl.read_file(fname.c_str(), &err);
    if (err != "no_err") {
        std::cout << "Error reading file into bufferlist: " << err << std::endl;
        delete rs;
        io_ctx.close();
        cluster.shutdown();
        return EXIT_FAILURE;
    }

    std::cout << "Writing: " << fname << "\nas: " << obj_name << std::endl;
    librados::AioCompletion *comp = librados::Rados::aio_create_completion();

    ret = rs->aio_write(obj_name, comp, bl, bl.length(), 0);
    if (ret < 0) {
        std::cerr << "Couldn't start aio_write! error " << ret << std::endl;
        return EXIT_FAILURE;
    }

    comp->wait_for_complete();
    ret = comp->get_return_value();
    if (ret < 0) {
        std::cerr << "aio_write failed! error " << ret << std::endl;
        return EXIT_FAILURE;
    }
    std::cout << "done with: " << fname << std::endl;

	comp->release();

    delete rs;
    io_ctx.close();
    cluster.shutdown();
}
</code></pre>

use gdb to tracing the `IoCtxImpl pointer`

<pre><code class="shell">
(gdb) b hello_radosstriper_aio.cc:111
Breakpoint 1 at 0x555555556c8e: file hello_radosstriper_aio.cc, line 111.
(gdb) b hello_radosstriper_aio.cc:112
Breakpoint 2 at 0x2c9d: file hello_radosstriper_aio.cc, line 112
(gdb) run 4 16777216 /home/xxx/5MB.zip 5MB.zip-2 pool.data.01
Starting program: /home/xxx/examples/hello_radosstriper_aio_cpp 4 16777216 /home/xxx/5MB.zip 5MB.zip-2 pool.data.01
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/x86_64-linux-gnu/libthread_db.so.1".
[New Thread 0x7fffeda18700 (LWP 2084898)]
[New Thread 0x7fffed217700 (LWP 2084899)]
[New Thread 0x7fffeca16700 (LWP 2084900)]
[New Thread 0x7fffec215700 (LWP 2084901)]
[New Thread 0x7fffeba14700 (LWP 2084902)]
[New Thread 0x7fffeb213700 (LWP 2084903)]
[New Thread 0x7fffeaa12700 (LWP 2084904)]
[Thread 0x7fffeaa12700 (LWP 2084904) exited]
[Thread 0x7fffeb213700 (LWP 2084903) exited]
[Thread 0x7fffeba14700 (LWP 2084902) exited]
[Thread 0x7fffec215700 (LWP 2084901) exited]
[New Thread 0x7fffec215700 (LWP 2084905)]
[New Thread 0x7fffeba14700 (LWP 2084906)]
[New Thread 0x7fffeb213700 (LWP 2084907)]
[New Thread 0x7fffeaa12700 (LWP 2084908)]
[New Thread 0x7fffea211700 (LWP 2084909)]
[New Thread 0x7fffe9a10700 (LWP 2084910)]
[New Thread 0x7fffe920f700 (LWP 2084911)]
[New Thread 0x7fffe8a0e700 (LWP 2084912)]
[New Thread 0x7fffe820d700 (LWP 2084913)]
[New Thread 0x7fffe7a0c700 (LWP 2084914)]
Connected to Cluster
Pool alignment: 0
Writing: /home/xxx/5MB.zip
as: 5MB.zip-2
done with: /home/xxx/5MB.zip

Thread 1 "hello_radosstri" hit Breakpoint 3, main (argc=6, argv=0x7fffffffe178) at hello_radosstriper_aio.cc:111
111	    io_ctx.close();
(gdb) p io_ctx
$1 = {io_ctx_impl = 0x555555d84680}
(gdb) p io_ctx->io_ctx_impl->ref_cnt
$2 = {<std::__atomic_base<unsigned long>> = {static _S_alignment = 8, _M_i = 4}, static is_always_lock_free = true}
(gdb) c
Continuing.

Thread 1 "hello_radosstri" hit Breakpoint 1, main (argc=6, argv=0x7fffffffe178) at hello_radosstriper_aio.cc:112
112	    cluster.shutdown();
(gdb) p ((librados::IoCtxImpl*) 0x555555d84680)->ref_cnt
$3 = {<std::__atomic_base<unsigned long>> = {static _S_alignment = 8, _M_i = 1}, static is_always_lock_free = true}
(gdb)
</code></pre>

from the debug information in GDB, it can be seen that even after ioctx->close() has been executed, ioctxImpl can still be accessed. Additionally, the reference count is not zero, indicating that ioctxImpl has leaked.

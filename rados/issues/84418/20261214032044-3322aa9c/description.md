h3. Problem

rados_aio_exec() and the C rados_aio_read() take a caller buffer. When the reply arrives, IoCtxImpl::C_aio_Complete::finish() is meant to return -ERANGE if the reply does not fit. Since the fix for #23964 it decides that from whether the reply bufferlist is contiguous, not from its length:

<pre>
if (c->out_buf && !c->blp->is_contiguous()) {
  c->rval = -ERANGE;
} else {
  ...copy c->blp->length() bytes into c->out_buf...
</pre>

The layout of the reply says nothing about its length, so this goes wrong both ways:

* With ms_mode secure the reply is decrypted into several buffers. Every rados_aio_exec() that returns data then fails with -ERANGE, although the data fits. LibRadosAio.ExecuteClass fails in secure mode and passes in crc mode.
* With ms_mode crc a reply that is longer than the buffer usually arrives in one buffer and is copied whole into the caller's buffer. A class method that returns 13 bytes into a 5 byte buffer writes 8 bytes past its end.

rados_exec() (the sync call) is not affected: it compares the length.

h3. How to reproduce

On a vstart cluster with ms_cluster_mode, ms_service_mode and ms_client_mode set to secure:

<pre>
ceph_test_rados_api_aio --gtest_filter='LibRadosAio.ExecuteClass'
</pre>

ExecuteClass fails: the completion returns -34 instead of 13.

For the overflow, call hello.say_hello with rados_aio_exec() and a 5 byte output buffer on a crc connection: the call returns 13 and the bytes after the buffer are overwritten.

h3. Test results

ceph_test_rados_api_aio, main with and without the fix:

|_. ms_mode |_. main |_. main + fix |
| crc | ExecuteClassSmallBuffer: returns 13 and overwrites 8 bytes past the buffer | 16/16 passed |
| secure | ExecuteClass: -34 (ERANGE) | 16/16 passed |

h3. Fix

Keep the caller's buffer length in the completion, return -ERANGE when the reply is longer than it (as rados_exec() does), and copy with an iterator, which handles a reply in several buffers. A new test, LibRadosAio.ExecuteClassSmallBuffer, checks that a too small buffer gets -ERANGE with nothing written past it, and that an exact fit works.

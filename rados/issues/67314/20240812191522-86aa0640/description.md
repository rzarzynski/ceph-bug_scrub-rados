After upgrading from Luminous to Nautilus(v14.2.22) we encountered an occasional lock-up of ceph-osd processes with 100% CPU usage. For symptoms and impact, see https://lists.ceph.io/hyperkitty/list/ceph-users@ceph.io/thread/Z5VM2BS4PWYLZVI4JKRS7PBB46GV52ZF/

We isolated this to our collectd monitoring behaviour which calls @ceph perf dump@ and then @ceph perf reset osd@ for every OSD and every sample.

I was able to reproduce the bug after about 30 minutes with two terminals running a tight loop against a single OSD with the same commands.
<pre><code class="shell">
while true; do date; /usr/bin/ceph daemon osd.26 perf dump -f json > /dev/null; done
</code></pre>
and
<pre><code class="shell">
while true; do date; /usr/bin/ceph daemon osd.26 perf reset osd; done
</code></pre>
</pre>
(I have not replicated this in @main@, but the relevant code does not appear to be changed since Nautilus.)

Taking a core dump of the stuck OSD we found it was locked up in a tight loop that was the subject of another bug report: https://tracker.ceph.com/issues/25211

<pre><code class="shell">
$ gdb /usr/bin/ceph-osd core.24548

(gdb) threads
...
7 Thread 0x7fc691003700 (LWP 24643) PerfCounters::perf_counter_data_any_d::read_avg (this=0xf6e4e80) at /build/ceph-14.2.22/src/common/perf_counters.h:209
...

(gdb) thread 7
(gdb) bt
#0  PerfCounters::perf_counter_data_any_d::read_avg (this=0xf6e4e80) at /build/ceph-14.2.22/src/common/perf_counters.h:209
#1  PerfCounters::dump_formatted_generic (this=0x29978b20, f=f@entry=0x2996f500, schema=schema@entry=false, histograms=histograms@entry=false, counter="") at /build/ceph-14.2.22/src/common/perf_counters.cc:420
#2  0x0000000001044dc5 in PerfCountersCollectionImpl::dump_formatted_generic (this=0xad78a60, f=0x2996f500, schema=false, histograms=false, logger="", counter="") at /build/ceph-14.2.22/src/common/perf_counters.cc:137
#3  0x0000000001047254 in PerfCountersCollectionImpl::dump_formatted (counter="", logger="", schema=false, f=<optimized out>, this=0xad78a60) at /build/ceph-14.2.22/src/common/perf_counters.h:325
#4  PerfCountersCollection::dump_formatted (this=0xad78a30, f=<optimized out>, schema=<optimized out>, logger="", counter="") at /build/ceph-14.2.22/src/common/perf_counters_collection.cc:40
#5  0x0000000000f2e966 in CephContext::do_command (this=0xae16000, command=..., cmdmap=std::map with 2 elements = {...}, format=..., out=0x7fc691000420) at /build/ceph-14.2.22/src/common/ceph_context.cc:479
#6  0x0000000000f334e4 in CephContextHook::call (this=<optimized out>, command=..., cmdmap=..., format=..., out=...) at /build/ceph-14.2.22/src/common/ceph_context.cc:449
#7  0x0000000000f0d2ba in AdminSocket::execute_command (this=this@entry=0xad6aa80, cmd="{\"prefix\": \"perf dump\", \"format\": \"json-pretty\"}", out=...) at /build/ceph-14.2.22/src/common/admin_socket.cc:417
#8  0x0000000000f0e0c1 in AdminSocket::do_accept (this=this@entry=0xad6aa80) at /build/ceph-14.2.22/src/common/admin_socket.cc:343
#9  0x0000000000f0ec78 in AdminSocket::entry (this=0xad6aa80) at /build/ceph-14.2.22/src/common/admin_socket.cc:243
#10 0x000000000165ad6f in execute_native_thread_routine ()
#11 0x00007fc696b456ba in start_thread (arg=0x7fc691003700) at pthread_create.c:333
#12 0x00007fc69614c48d in clone () at ../sysdeps/unix/sysv/linux/x86_64/clone.S:109

(gdb) print avgcount
$1 = {<std::__atomic_base<unsigned long>> = {static _S_alignment = 8, _M_i = 30103}, static is_always_lock_free = true}
(gdb) print avgcount2
$2 = {<std::__atomic_base<unsigned long>> = {static _S_alignment = 8, _M_i = 30102}, static is_always_lock_free = true}
</code></pre>

Here, we can see that @avgcount@ is 30103 and @avgcount2@ is 30102. And from the code, we can see the below loop will only exit if they are equal.

From https://github.com/ceph/ceph/blob/v14.2.22/src/common/perf_counters.h#L204:
<pre><code class="cpp">
    // read <sum, count> safely by making sure the post- and pre-count
    // are identical; in other words the whole loop needs to be run
    // without any intervening calls to inc, set, or tinc.
    pair<uint64_t,uint64_t> read_avg() const {
      uint64_t sum, count;
      do {
	count = avgcount2;
	sum = u64;
      } while (avgcount != count);
      return make_pair(sum, count);
    }
</code></pre>


The various increment functions will always complete and won't cause this for long, even if they are interleaved. However, the @reset@ function has an absolute value set for these, and there are at least two ways it could be interleaved to produce the problem.

Function _reset_ from https://github.com/ceph/ceph/blob/v14.2.22/src/common/perf_counters.h#L189:
<pre><code class="cpp">
    void reset()
    {
      if (type != PERFCOUNTER_U64) {
	    u64 = 0;
	    avgcount = 0;
	    avgcount2 = 0;
      }
      if (histogram) {
        histogram->reset();
      }
    }
</code></pre>

If the reset() is interleaved with an inc() thread.
<pre>
Before:
    data.avgcount = 100
    data.avgcount2 = 100
    data.u64 = 99

Thread pre-emption inc() vs reset():

     thread1 : inc(v)           |    thread2: reset()
                                |
                                |    u64 = 0;
                                |    avgcount = 0;
     data.avgcount++;           |    
     data.u64 += amt;           |
     data.avgcount2++;          |    
                                |    avgcount2 = 0;
                                | 
                                \/    
After:
    data.avgcount = 1
    data.avgcount2 = 0
    data.u64 = 1
</pre>


If the inc() is interleaved by the reset() thread.
<pre>
Before:
    data.avgcount = 100
    data.avgcount2 = 100
    data.u64 = 99

Thread pre-emption inc() vs reset():

     thread1 : inc(v)           |    thread2: reset()
                                |
     data.avgcount++;           |    
                                |    u64 = 0;
                                |    avgcount = 0;
                                |    avgcount2 = 0;
     data.u64 += amt;           |
     data.avgcount2++;          |    
                                | 
                               \/    

After:
    data.avgcount = 0
    data.avgcount2 = 1
    data.u64 = 1 or 0
</pre>

With these values now out of sync, the increments continue just fine. The only affected function is @read_avg@ which can never exit.

There are several options to resolve this, and tradeoffs to consider. I'll post a few changes below, but project maintainers will be better placed to understand the design decisions and drawbacks of each.

Incidentally, it appears that the values are likely to only ever be 1 away from each other. Prior to this bugfix, the loop *may* have exited if it was interleaved with an @inc@ operation (as @avgcount@ would be increased first, resulting in them matching for a short time): https://tracker.ceph.com/issues/25211

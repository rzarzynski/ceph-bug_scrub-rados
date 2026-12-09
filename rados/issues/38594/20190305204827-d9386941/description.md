<pre>
/build/ceph-13.2.4-439-gc605b54/src/common/Mutex.cc: 110: FAILED assert(r == 0)

 ceph version 13.2.4-439-gc605b54 (c605b54426d432f903c1c5600c07180edb10f26f) mimic (stable)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x102) [0x7fc1d3e2ac12]
 2: (()+0x282dd7) [0x7fc1d3e2add7]
 3: (Mutex::Lock(bool)+0x1de) [0x7fc1d3dffd1e]
 4: (PG::lock(bool) const+0x17) [0x5622a2720c87]
 5: (()+0x4fa970) [0x5622a27d5970]
 6: (FunctionContext::finish(int)+0x2c) [0x5622a26e5d9c]
 7: (Context::complete(int)+0x9) [0x5622a26d5ee9]
 8: (Finisher::finisher_thread_entry()+0x12e) [0x7fc1d3e291ae]
 9: (()+0x76db) [0x7fc1d250e6db]
 10: (clone()+0x3f) [0x7fc1d14d288f]
 NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.
</pre>

/a/yuriw-2019-03-01_16:29:01-powercycle-mimic-distro-basic-smithi/3654101/

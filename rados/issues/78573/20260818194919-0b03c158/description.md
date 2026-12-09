This command works as intended, creating its own pool for the test:

<pre><code class="shell">
ceph_test_rados_io_sequence -s 5,5 --checkconsistency
</code></pre>

However, when the user specifies their own EC pool, the test asserts. Here are the commands that were used to setup the pool, and the command that failed:

<pre><code class="shell">
ceph osd erasure-code-profile set reedsol plugin=isa k=5 m=1 technique=reed_sol_van stripe_unit=4K crush-failure-domain=osd
ceph osd pool create rbd_erasure erasure reedsol
ceph osd pool application enable rbd_erasure rbd
ceph osd pool set rbd_erasure allow_ec_overwrites true
ceph osd pool set rbd_erasure allow_ec_optimizations true

ceph_test_rados_io_sequence --pool rbd_erasure -s 5,5 --checkconsistency
</code></pre>

This crash seems to happen the first time a sequence attempts a Consistency op.

<pre><code class="shell">
   -25> 2026-07-22T15:42:45.012+0100 7f12dcebdb00  0 = test pool=rbd_erasure threads=1 blocksize=2048 =
   -24> 2026-07-22T15:42:45.012+0100 7f12dcebdb00  0 == test SEQUENCE_SEQ5 Permutation of length sequential writes (seqseed 892653398) ==
   -23> 2026-07-22T15:42:45.012+0100 7f12dcebdb00 10 monclient: _send_mon_message to mon.a at v2:127.0.0.1:40000/0
   -22> 2026-07-22T15:42:45.013+0100 7f12c7fff6c0 10 monclient: handle_get_version_reply finishing 1 version 78
   -21> 2026-07-22T15:42:45.013+0100 7f12cd1896c0 10 monclient: _renew_subs
   -20> 2026-07-22T15:42:45.013+0100 7f12cd1896c0 10 monclient: _send_mon_message to mon.a at v2:127.0.0.1:40000/0
   -19> 2026-07-22T15:42:45.014+0100 7f12dcebdb00  5 test Step 0: Create (size=2K)
   -18> 2026-07-22T15:42:45.015+0100 7f12cf18d6c0 10 monclient: get_auth_request con 0x1ca08b0 auth_method 0
   -17> 2026-07-22T15:42:45.040+0100 7f12dcebdb00  5 test Step 1: Barrier
   -16> 2026-07-22T15:42:45.040+0100 7f12dcebdb00  5 test Step 2: Write1 (offset1=0,length1=2K)
   -15> 2026-07-22T15:42:45.050+0100 7f12dcebdb00  5 test Step 3: Barrier
   -14> 2026-07-22T15:42:45.050+0100 7f12dcebdb00  5 test Step 4: Consistency
   -13> 2026-07-22T15:42:45.050+0100 7f12dcebdb00 10 start_mon_command cmd=[{
    "prefix": "osd map",
    "pool": "rbd_erasure",
    "object": "test",
    "nspace": "",
    "format": "json"
}
]
   -12> 2026-07-22T15:42:45.050+0100 7f12dcebdb00 10 monclient: _send_command 16 [{
    "prefix": "osd map",
    "pool": "rbd_erasure",
    "object": "test",
    "nspace": "",
    "format": "json"
}
]
   -11> 2026-07-22T15:42:45.050+0100 7f12dcebdb00 10 monclient: _send_mon_message to mon.a at v2:127.0.0.1:40000/0
   -10> 2026-07-22T15:42:45.053+0100 7f12c7fff6c0 10 monclient: handle_mon_command_ack 16 [{
    "prefix": "osd map",
    "pool": "rbd_erasure",
    "object": "test",
    "nspace": "",
    "format": "json"
}
]
    -9> 2026-07-22T15:42:45.053+0100 7f12c7fff6c0 10 monclient: _finish_command 16 = system:0 
    -8> 2026-07-22T15:42:45.060+0100 7f12dcebdb00  1 lockdep reusing last freed id 39
    -7> 2026-07-22T15:42:45.063+0100 7f12dcebdb00  1 lockdep reusing last freed id 39
    -6> 2026-07-22T15:42:45.063+0100 7f12dcebdb00 10 start_mon_command cmd=[{
    "prefix": "osd map",
    "pool": "rbd_erasure",
    "object": "test",
    "nspace": "",
    "format": "json"
}
]
    -5> 2026-07-22T15:42:45.063+0100 7f12dcebdb00 10 monclient: _send_command 17 [{
    "prefix": "osd map",
    "pool": "rbd_erasure",
    "object": "test",
    "nspace": "",
    "format": "json"
}
]
    -4> 2026-07-22T15:42:45.063+0100 7f12dcebdb00 10 monclient: _send_mon_message to mon.a at v2:127.0.0.1:40000/0
    -3> 2026-07-22T15:42:45.067+0100 7f12c7fff6c0 10 monclient: handle_mon_command_ack 17 [{
    "prefix": "osd map",
    "pool": "rbd_erasure",
    "object": "test",
    "nspace": "",
    "format": "json"
}
]
    -2> 2026-07-22T15:42:45.067+0100 7f12c7fff6c0 10 monclient: _finish_command 17 = system:0 
    -1> 2026-07-22T15:42:45.072+0100 7f12dcebdb00 -1 /work/ceph/src/common/io_exerciser/RadosIo.cc: In function 'virtual void ceph::io_exerciser::RadosIo::applyIoOp(IoOp &)' thread 7f12dcebdb00 time 2026-07-22T15:42:45.070035+0100
/work/ceph/src/common/io_exerciser/RadosIo.cc: 200: FAILED ceph_assert(is_consistent)
</code></pre>

Either, pool configurations that are not compatible with the Consistency op should return before attempting to execute the sequence (like how replica pools are handled currently). Or, preferably, the consistency op should be improved to work with more/all EC pool configurations.

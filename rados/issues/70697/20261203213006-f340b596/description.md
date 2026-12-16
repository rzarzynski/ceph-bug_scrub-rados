Note, this bug requires manifest objects:

From teuthology.log in the below run:

<pre>
...
  tasks:
...
  - rados:
      clients:
      - client.0
      dedup_chunk_algo: fastcdc
      dedup_chunk_size: '131072'
      enable_dedup: true
      low_tier_pool: low_tier
...
      set_chunk: true
</pre>

client.4658.0:1989 blocks because the most recent clone is unreadable:

<pre>
 -2559> 2025-03-25T14:03:38.811+0000 7f483ad86640 10 osd.15 pg_epoch: 80 pg[4.0( v 64'63 lc 51'38 (0'0,64'63] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 crt=64'63 lcod 48'36 mlcod 0'0 active+recovering rops=2 m=6 mbc={255={(1+1)=4,(2+1)=1}} trimq=[13~2]] operator(): clone 4:00848baf:::smithi18430620-29:c is unreadable, waiting
</pre>

This kicks off recovery on 4:00848baf:::smithi18430620-29:c.

client.4658.0:1990 then blocks upon trying to lock apparently head:

<pre>
 -2484> 2025-03-25T14:03:38.815+0000 7f483ed8e640 10 osd.15 pg_epoch: 80 pg[4.0( v 64'63 lc 51'38 (0'0,64'63] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 crt=64'63 lcod 48'36 mlcod 0'0 active+recovering rops=3 m=6 mbc={255={(1+1)=4,(2+1)=1}} trimq=[13~2]] do_op osd_op(client.4658.0:1990 4.0 4:00848baf:::smithi18430620-29:head [rollback 9] snapc 15=[15,13,12,11,10,f,e,d,a,9,7,6] ondisk+write+known_if_redirected+supports_pool_eio e79) may_write -> write-ordered flags ondisk+write+known_if_redirected+supports_pool_eio
...
 -2472> 2025-03-25T14:03:38.815+0000 7f483ed8e640 20 osd.15 pg_epoch: 80 pg[4.0( v 64'63 lc 51'38 (0'0,64'63] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 crt=64'63 lcod 48'36 mlcod 0'0 active+recovering rops=3 m=6 mbc={255={(1+1)=4,(2+1)=1}} trimq=[13~2]] do_op waiting for rw locks
 -2471> 2025-03-25T14:03:38.815+0000 7f483ed8e640 10 osd.15 80 dequeue_op osd_op(client.4658.0:1990 4.0 4:00848baf:::smithi18430620-29:head [rollback 9] snapc 15=[15,13,12,11,10,f,e,d,a,9,7,6] ondisk+write+known_if_redirected+supports_pool_eio e79) v9 finish
</pre>

These two are then requeued out of order and we get:

<pre>
src/osd/PrimaryLogPG.cc: 4334: ceph_abort_msg("out of order op")
</pre>

Noticed in: 
https://pulpito.ceph.com/akupczyk-2025-03-25_11:54:00-rados-aclamk-wip-ifed-fix-bluefs-reserved2-distro-default-smithi/8208443/

<pre>
    -1> 2025-03-25T14:03:38.843+0000 7f483ed8e640 -1 ./src/osd/PrimaryLogPG.cc: In function 'void PrimaryLogPG::execute_ctx(PrimaryLogPG::OpContext*)' thread 7f483ed8e640 time 2025-03-25T14:03:38.841615+0000
./src/osd/PrimaryLogPG.cc: 4334: ceph_abort_msg("out of order op")

 ceph version 20.0.0-311-geb461b4f (eb461b4fca243d9ac5885cfa9e5d5bf1b6af1fcb) tentacle (dev)
 1: (ceph::__ceph_abort(char const*, int, char const*, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&)+0xb7) [0x5648d63c0c22]
 2: ceph-osd(+0x3a6514) [0x5648d6356514]
 3: (PrimaryLogPG::do_op(boost::intrusive_ptr<OpRequest>&)+0x343a) [0x5648d662105a]
 4: (OSD::dequeue_op(boost::intrusive_ptr<PG>, boost::intrusive_ptr<OpRequest>, ThreadPool::TPHandle&)+0x197) [0x5648d656e7f7]
 5: (ceph::osd::scheduler::PGOpItem::run(OSD*, OSDShard*, boost::intrusive_ptr<PG>&, ThreadPool::TPHandle&)+0x69) [0x5648d67af9e9]
 6: (OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xa76) [0x5648d65798f6]
 7: (ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x293) [0x5648d6a9da43]
 8: ceph-osd(+0xaedfc4) [0x5648d6a9dfc4]
 9: /lib/x86_64-linux-gnu/libc.so.6(+0x94b43) [0x7f485def8b43]
 10: /lib/x86_64-linux-gnu/libc.so.6(+0x126a00) [0x7f485df8aa00]
</pre>

Excerpt from previous actions done by the thread:
<pre>
   -48> 2025-03-25T14:03:38.839+0000 7f483ed8e640 20 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] make_writeable 4:00848baf:::smithi18430620-29:head done, snapset=15=[]:{c=[a,9,7,6]}
   -47> 2025-03-25T14:03:38.839+0000 7f483ed8e640 20 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] finish_ctx 4:00848baf:::smithi18430620-29:head 0x5648f3457b00 op modify
   -46> 2025-03-25T14:03:38.839+0000 7f483ed8e640 10 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] get_object_context: found obc in cache: obc(4:00848baf:::smithi18430620-29:c rwstate(none n=0 w=0))
   -45> 2025-03-25T14:03:38.839+0000 7f483ed8e640 10 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] get_object_context: obc(4:00848baf:::smithi18430620-29:c rwstate(none n=0 w=0)) oi: 4:00848baf:::smithi18430620-29:c(64'60 osd.3.0:36 manifest s 2470596 uv 3 alloc_hint [0 0 0] manifest(chunked {0=(len: 508967 oid: 3:6104ac26:::36e59fa480a4907baed88541cb98e40e01e70ab3c6abda8f94b1dce79a103e61:0 offset: 0 flags: ),508967=(len: 78137 oid: 3:a746c910:::5db3eb5ca8bc0cc57be6d5c01add6129e2c07b0ad4b0a9e84ea0216a16505d79:0 offset: 0 flags: ),587104=(len: 263613 oid: 3:99f8fec1:::bd8a764e9e8954485f12d0cc3ae84dcd54edad82e72b750d5e4f0c9e7ad58a43:0 offset: 0 flags: ),850717=(len: 524288 oid: 3:2f9733d1:::3ddfda8d50c551049ddf1638bd1111a64cb762f80eaa1776ae1064e144aadca6:0 offset: 0 flags: ),1375005=(len: 231110 oid: 3:7e452cf5:::485169f64e1fc475257373f12d4ecc4250f55e60f361b20255f21974bac3daa4:0 offset: 0 flags: ),1606115=(len: 157396 oid: 3:b42a63d0:::3b518b76c01470f41650b9bfe60afe678d9bc175ee3d079dc7e66b74f52cae5b:0 offset: 0 flags: ),1763511=(len: 349759 oid: 3:c38d40b0:::2a7478fbd144b119642404a04aeab27a85de6bdc33ed2b0789bcea58d4085554:0 offset: 0 flags: ),2113270=(len: 357326 oid: 3:9ae2327c:::60a8ec7cf375aa10b051d8a5b6ec164fbe598938bd475e87a2d7d30197d400ef:0 offset: 0 flags: )})) exists: 1 ssc(4:00848baf:::smithi18430620-29:snapdir snapset: 15=[]:{c=[a,9,7,6]} ref: 2 registered: 1 exists: 1)
   -44> 2025-03-25T14:03:38.839+0000 7f483ed8e640 10 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]]  set mtime to 2025-03-25T14:03:37.820267+0000
   -43> 2025-03-25T14:03:38.839+0000 7f483ed8e640 10 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]]  final snapset 15=[]:{c=[a,9,7,6]} in 4:00848baf:::smithi18430620-29:head
   -42> 2025-03-25T14:03:38.839+0000 7f483ed8e640 20 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] finish_ctx object 4:00848baf:::smithi18430620-29:head marks clean_regions clean_offsets: [(0, 2470596), (2470596, 18446744073707081019)], clean_omap: true, new_object: false
   -41> 2025-03-25T14:03:38.839+0000 7f483ed8e640 20 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] execute_ctx alloc reply 0x5648f36dca00 result 0
   -40> 2025-03-25T14:03:38.839+0000 7f483ed8e640 10 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] PeeringState::calc_trim_to_aggressive limit = 64'63
   -39> 2025-03-25T14:03:38.839+0000 7f483ed8e640 20 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]]  op order client.4658 tid 1989 last was 1990
   -38> 2025-03-25T14:03:38.839+0000 7f483ed8e640 -1 osd.15 pg_epoch: 80 pg[4.0( v 80'64 lc 62'54 (0'0,80'64] local-lis/les=79/80 n=5 ec=33/33 lis/c=79/71 les/c/f=80/72/0 sis=79) [15,6] r=0 lpr=79 pi=[71,79)/1 pct=64'63 crt=80'64 mlcod 0'0 active+recovering rops=1 m=3 mbc={255={(1+1)=3}} trimq=[13~2]] bad op order, already applied 1990 > this 1989

</pre>

Two of our osds hit these assert and now they are down.

<pre><code class="c">
   -10> 2018-04-29 23:18:01.237866 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.3e9s1( v 49315'28553 (46049'27009,49315'28553] local-lis/les=157492/157503 n=7220 ec=488/66 lis/c 157492/137632 les/c/f 157503/137634/110032 157485/157492/151703) [146,33,975,252,861,231]/[146,33,416,252,68,574]p146(0) r=1 lpr=157503 pi=[137632,157492)/8 crt=49314'28552 lcod 0'0 unknown NOTIFY] enter Start
    -9> 2018-04-29 23:18:01.237876 7fa8fbe08700  1 osd.33 pg_epoch: 157504 pg[6.3e9s1( v 49315'28553 (46049'27009,49315'28553] local-lis/les=157492/157503 n=7220 ec=488/66 lis/c 157492/137632 les/c/f 157503/137634/110032 157485/157492/151703) [146,33,975,252,861,231]/[146,33,416,252,68,574]p146(0) r=1 lpr=157503 pi=[137632,157492)/8 crt=49314'28552 lcod 0'0 unknown NOTIFY] state<Start>: transitioning to Stray
    -8> 2018-04-29 23:18:01.237887 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.3e9s1( v 49315'28553 (46049'27009,49315'28553] local-lis/les=157492/157503 n=7220 ec=488/66 lis/c 157492/137632 les/c/f 157503/137634/110032 157485/157492/151703) [146,33,975,252,861,231]/[146,33,416,252,68,574]p146(0) r=1 lpr=157503 pi=[137632,157492)/8 crt=49314'28552 lcod 0'0 unknown NOTIFY] exit Start 0.000021 0 0.000000
    -7> 2018-04-29 23:18:01.237897 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.3e9s1( v 49315'28553 (46049'27009,49315'28553] local-lis/les=157492/157503 n=7220 ec=488/66 lis/c 157492/137632 les/c/f 157503/137634/110032 157485/157492/151703) [146,33,975,252,861,231]/[146,33,416,252,68,574]p146(0) r=1 lpr=157503 pi=[137632,157492)/8 crt=49314'28552 lcod 0'0 unknown NOTIFY] enter Started/Stray
    -6> 2018-04-29 23:18:01.238745 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.6f0s0( v 49315'28967 (46049'27467,49315'28967] lb MIN (bitwise) local-lis/les=157082/157092 n=0 ec=2496/66 lis/c 157082/156477 les/c/f 157092/156538/110032 157424/157424/157424) [2147483647,28,554,167,601,331]p28(1) r=-1 lpr=157485 pi=[156477,157424)/2 crt=49315'28967 lcod 0'0 unknown NOTIFY] exit Reset 25.049585 20 0.000098
    -5> 2018-04-29 23:18:01.238770 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.6f0s0( v 49315'28967 (46049'27467,49315'28967] lb MIN (bitwise) local-lis/les=157082/157092 n=0 ec=2496/66 lis/c 157082/156477 les/c/f 157092/156538/110032 157424/157424/157424) [2147483647,28,554,167,601,331]p28(1) r=-1 lpr=157485 pi=[156477,157424)/2 crt=49315'28967 lcod 0'0 unknown NOTIFY] enter Started
    -4> 2018-04-29 23:18:01.238782 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.6f0s0( v 49315'28967 (46049'27467,49315'28967] lb MIN (bitwise) local-lis/les=157082/157092 n=0 ec=2496/66 lis/c 157082/156477 les/c/f 157092/156538/110032 157424/157424/157424) [2147483647,28,554,167,601,331]p28(1) r=-1 lpr=157485 pi=[156477,157424)/2 crt=49315'28967 lcod 0'0 unknown NOTIFY] enter Start
    -3> 2018-04-29 23:18:01.238792 7fa8fbe08700  1 osd.33 pg_epoch: 157504 pg[6.6f0s0( v 49315'28967 (46049'27467,49315'28967] lb MIN (bitwise) local-lis/les=157082/157092 n=0 ec=2496/66 lis/c 157082/156477 les/c/f 157092/156538/110032 157424/157424/157424) [2147483647,28,554,167,601,331]p28(1) r=-1 lpr=157485 pi=[156477,157424)/2 crt=49315'28967 lcod 0'0 unknown NOTIFY] state<Start>: transitioning to Stray
    -2> 2018-04-29 23:18:01.238803 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.6f0s0( v 49315'28967 (46049'27467,49315'28967] lb MIN (bitwise) local-lis/les=157082/157092 n=0 ec=2496/66 lis/c 157082/156477 les/c/f 157092/156538/110032 157424/157424/157424) [2147483647,28,554,167,601,331]p28(1) r=-1 lpr=157485 pi=[156477,157424)/2 crt=49315'28967 lcod 0'0 unknown NOTIFY] exit Start 0.000021 0 0.000000
    -1> 2018-04-29 23:18:01.238814 7fa8fbe08700  5 osd.33 pg_epoch: 157504 pg[6.6f0s0( v 49315'28967 (46049'27467,49315'28967] lb MIN (bitwise) local-lis/les=157082/157092 n=0 ec=2496/66 lis/c 157082/156477 les/c/f 157092/156538/110032 157424/157424/157424) [2147483647,28,554,167,601,331]p28(1) r=-1 lpr=157485 pi=[156477,157424)/2 crt=49315'28967 lcod 0'0 unknown NOTIFY] enter Started/Stray
     0> 2018-04-29 23:18:01.239367 7fa8fc609700 -1 /build/ceph-12.2.4/src/osd/PG.cc: In function 'void PG::start_peering_interval(OSDMapRef, const std::vector<int>&, int, const std::vector<int>&, int, ObjectStore::Transaction*)' thread 7fa8fc609700 time 2018-04-29 23:18:01.235920
/build/ceph-12.2.4/src/osd/PG.cc: 5450: FAILED assert(info.history.same_interval_since != 0)

 ceph version 12.2.4 (52085d5249a80c5f5121a76d6288429f35e4e77b) luminous (stable)
 1: (ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x102) [0x56502dfd6872]
 2: (PG::start_peering_interval(std::shared_ptr<OSDMap const>, std::vector<int, std::allocator<int> > const&, int, std::vector<int, std::allocator<int> > const&, int, ObjectStore::Transaction*)+0x151e) [0x56502dab63fe]
 3: (PG::RecoveryState::Reset::react(PG::AdvMap const&)+0x479) [0x56502dab69c9]
 4: (boost::statechart::simple_state<PG::RecoveryState::Reset, PG::RecoveryState::RecoveryMachine, boost::mpl::list<mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na, mpl_::na>, (boost::statechart::history_mode)0>::react_impl(boost::statechart::event_base const&, void const*)+0x166) [0x56502db02186]
 5: (boost::statechart::state_machine<PG::RecoveryState::RecoveryMachine, PG::RecoveryState::Initial, std::allocator<void>, boost::statechart::null_exception_translator>::process_event(boost::statechart::event_base const&)+0x69) [0x56502dad7a69]
 6: (PG::handle_advance_map(std::shared_ptr<OSDMap const>, std::shared_ptr<OSDMap const>, std::vector<int, std::allocator<int> >&, int, std::vector<int, std::allocator<int> >&, int, PG::RecoveryCtx*)+0x496) [0x56502da9b2e6]
 7: (OSD::advance_pg(unsigned int, PG*, ThreadPool::TPHandle&, PG::RecoveryCtx*, std::set<boost::intrusive_ptr<PG>, std::less<boost::intrusive_ptr<PG> >, std::allocator<boost::intrusive_ptr<PG> > >*)+0x2e4) [0x56502d9dec74]
 8: (OSD::process_peering_events(std::__cxx11::list<PG*, std::allocator<PG*> > const&, ThreadPool::TPHandle&)+0x1e4) [0x56502d9dfba4]
 9: (ThreadPool::BatchWorkQueue<PG>::_void_process(void*, ThreadPool::TPHandle&)+0x27) [0x56502da535f7]
 10: (ThreadPool::worker(ThreadPool::WorkThread*)+0xdb9) [0x56502dfdd779]
 11: (ThreadPool::WorkThread::entry()+0x10) [0x56502dfde880]
 12: (()+0x76ba) [0x7fa9289b96ba]
 13: (clone()+0x6d) [0x7fa927a3041d]
 NOTE: a copy of the executable, or `objdump -rdS <executable>` is needed to interpret this.


</code></pre>

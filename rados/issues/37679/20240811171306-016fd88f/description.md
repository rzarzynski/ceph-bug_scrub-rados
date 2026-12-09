FAILED assert(get_parent()->get_log().get_log().objects.count(soid) && (get_parent()->get_log().get_log().objects.find(soid)->second->op == pg_log_entry_t::LOST_REVERT) && (get_parent()->get_log().get_log().objects.find( soid)->second->reverting_to == v))


(ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x110) [0x55af25f3d190]
(ReplicatedBackend::prepare_pull(eversion_t, hobject_t const&, std::shared_ptr<ObjectContext>, ReplicatedBackend::RPGHandle*)+0x6bb) [0x55af25c8d92b]
(ReplicatedBackend::recover_object(hobject_t const&, eversion_t, std::shared_ptr<ObjectContext>, std::shared_ptr<ObjectContext>, PGBackend::RecoveryHandle*)+0x25e) [0x55af25c8e78e]
(PrimaryLogPG::recover_missing(hobject_t const&, eversion_t, int, PGBackend::RecoveryHandle*)+0x693) [0x55af25b2c553]
(PrimaryLogPG::recover_primary(unsigned long, ThreadPool::TPHandle&)+0xf3c) [0x55af25b691ac]
(PrimaryLogPG::start_recovery_ops(unsigned long, ThreadPool::TPHandle&, unsigned long*)+0x7ec) [0x55af25b7170c]
(OSD::do_recovery(PG*, unsigned int, unsigned long, ThreadPool::TPHandle&)+0x758) [0x55af259c0978]
(OSD::ShardedOpWQ::_process(unsigned int, ceph::heartbeat_handle_d*)+0xed9) [0x55af259d1479]
(ShardedThreadPool::shardedthreadpool_worker(unsigned int)+0x839) [0x55af25f42ca9]
(ShardedThreadPool::WorkThreadSharded::entry()+0x10) [0x55af25f44c40]
(()+0x7e25) [0x7fcc50aade25]
(clone()+0x6d) [0x7fcc4fba134d]

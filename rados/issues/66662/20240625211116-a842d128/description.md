The ceph-mon crashed when we expand the cephfs cluster, the more infomation is shown below: 

Ceph version:14.2.22
The related command:
<pre><code class="shell">
ceph-volume --cluster ceph lvm create --bluestore --data /dev/${disk_partition}
</code></pre>
The ceph-mon crashed after run:
<pre><code class="shell">
ceph osd crush set osd.${ceph_osd_id} ${weight} host=${host_rack_osd_add}
</code></pre>

The crash info:
<pre><code class="shell">
[root@cephfs01 posted]# ceph crash info 2024-06-05_09:36:04.608666Z_537c1f01-583e-40e0-95d2-c9dc8494e16b
{
    "os_version_id": "7", 
    "assert_condition": "arg->weight_set_positions > 0", 
    "utsname_release": "4.18.0_80.7.1.el8_0_bch_v1.0", 
    "os_name": "CentOS Linux", 
    "entity_name": "mon.cephfs02", 
    "assert_file": "/home/jenkins-build/build/workspace/ceph-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/gigantic/release/14.2.22/rpm/el7/BUILD/ceph-14.2.22/src/crush/CrushWrapper.cc", 
    "timestamp": "2024-06-05 09:36:04.608666Z", 
    "process_name": "ceph-mon", 
    "utsname_machine": "x86_64", 
    "assert_line": 1495, 
    "utsname_sysname": "Linux", 
    "os_version": "7 (Core)", 
    "os_id": "centos", 
    "assert_thread_name": "ms_dispatch", 
    "utsname_version": "#1 SMP Fri Dec 13 10:56:55 CST 2019", 
    "backtrace": [
        "(()+0xf630) [0x7ff2f1e6a630]", 
        "(gsignal()+0x37) [0x7ff2f0e6d387]", 
        "(abort()+0x148) [0x7ff2f0e6ea78]", 
        "(ceph::__ceph_assert_fail(char const*, char const*, int, char const*)+0x199) [0x7ff2f5061436]", 
        "(()+0x25d5af) [0x7ff2f50615af]", 
        "(CrushWrapper::adjust_item_weight_in_bucket(CephContext*, int, int, int, bool)+0x80b) [0x7ff2f55a441b]", 
        "(CrushWrapper::adjust_item_weight(CephContext*, int, int, bool)+0x7d) [0x7ff2f55a3a8d]", 
        "(CrushWrapper::adjust_item_weight_in_bucket(CephContext*, int, int, int, bool)+0x267) [0x7ff2f55a3e77]", 
        "(CrushWrapper::adjust_item_weight_in_loc(CephContext*, int, int, std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > > const&, bool)+0x36f) [0x7ff2f55a5c5f]", 
        "(CrushWrapper::insert_item(CephContext*, int, float, std::string, std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > > const&, bool)+0x5bc) [0x7ff2f55a654c]", 
        "(CrushWrapper::update_item(CephContext*, int, float, std::string, std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > > const&)+0x6dd) [0x7ff2f55aa75d]", 
        "(OSDMonitor::prepare_command_impl(boost::intrusive_ptr<MonOpRequest>, std::map<std::string, boost::variant<std::string, bool, long, double, std::vector<std::string, std::allocator<std::string> >, std::vector<long, std::allocator<long> >, std::vector<double, std::allocator<double> > >, std::less<void>, std::allocator<std::pair<std::string const, boost::variant<std::string, bool, long, double, std::vector<std::string, std::allocator<std::string> >, std::vector<long, std::allocator<long> >, std::vector<double, std::allocator<double> > > > > > const&)+0x5053) [0x56404df42e03]", 
        "(OSDMonitor::prepare_command(boost::intrusive_ptr<MonOpRequest>)+0x10d) [0x56404df5f78d]", 
        "(OSDMonitor::prepare_update(boost::intrusive_ptr<MonOpRequest>)+0x2a6) [0x56404df63116]", 
        "(PaxosService::dispatch(boost::intrusive_ptr<MonOpRequest>)+0x66d) [0x56404deeffcd]", 
        "(Monitor::handle_command(boost::intrusive_ptr<MonOpRequest>)+0x23a2) [0x56404de06fb2]", 
        "(Monitor::dispatch_op(boost::intrusive_ptr<MonOpRequest>)+0xa84) [0x56404de0c604]", 
        "(Monitor::_ms_dispatch(Message*)+0xcdb) [0x56404de0dd9b]", 
        "(Monitor::ms_dispatch(Message*)+0x26) [0x56404de3bd96]", 
        "(Dispatcher::ms_dispatch2(boost::intrusive_ptr<Message> const&)+0x26) [0x56404de38776]", 
        "(DispatchQueue::entry()+0x1699) [0x7ff2f5286699]", 
        "(DispatchQueue::DispatchThread::entry()+0xd) [0x7ff2f533464d]", 
        "(()+0x7ea5) [0x7ff2f1e62ea5]", 
        "(clone()+0x6d) [0x7ff2f0f35b0d]"
    ], 
    "utsname_hostname": "cephfs02.******", 
    "assert_msg": "/home/jenkins-build/build/workspace/ceph-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/gigantic/release/14.2.22/rpm/el7/BUILD/ceph-14.2.22/src/crush/CrushWrapper.cc: In function 'int CrushWrapper::adjust_item_weight_in_bucket(CephContext*, int, int, int, bool)' thread 7ff2d3c7f700 time 2024-06-05 17:36:04.549377\n/home/jenkins-build/build/workspace/ceph-build/ARCH/x86_64/AVAILABLE_ARCH/x86_64/AVAILABLE_DIST/centos7/DIST/centos7/MACHINE_SIZE/gigantic/release/14.2.22/rpm/el7/BUILD/ceph-14.2.22/src/crush/CrushWrapper.cc: 1495: FAILED ceph_assert(arg->weight_set_positions > 0)\n", 
    "crash_id": "2024-06-05_09:36:04.608666Z_537c1f01-583e-40e0-95d2-c9dc8494e16b", 
    "assert_func": "int CrushWrapper::adjust_item_weight_in_bucket(CephContext*, int, int, int, bool)", 
    "ceph_version": "14.2.22"
}
</code></pre>

The osd tree like this:
<pre><code class="shell">
[root@cephfs02]# ceph osd tree
ID   CLASS WEIGHT     TYPE NAME                                       STATUS REWEIGHT PRI-AFF 
-128                0 host cephfs43***-data                                
...
  -1                0 root default                                                            
 824   ssd          0 osd.824                                             up  1.00000 1.00000
</code></pre>

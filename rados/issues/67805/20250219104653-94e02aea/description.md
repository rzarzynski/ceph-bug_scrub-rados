/a/yuriw-2024-08-26_21:22:35-rados-wip-yuri2-testing-2024-08-26-1032-quincy-distro-default-smithi/7874394/remote/smithi190/crash/2024-08-26T23:39:23.706713Z_d3ef9937-9e51-468e-9ae6-a2227c32ebc9/meta
<pre>
{
    "crash_id": "2024-08-26T23:39:23.706713Z_d3ef9937-9e51-468e-9ae6-a2227c32ebc9",
    "timestamp": "2024-08-26T23:39:23.706713Z",
    "process_name": "ceph-osd",
    "entity_name": "osd.3",
    "ceph_version": "17.2.7-1518-g9d95874e",
    "utsname_hostname": "smithi190",
    "utsname_sysname": "Linux",
    "utsname_release": "5.14.0-496.el9.x86_64",
    "utsname_version": "#1 SMP PREEMPT_DYNAMIC Mon Aug 12 20:37:54 UTC 2024",
    "utsname_machine": "x86_64",
    "os_name": "CentOS Stream",
    "os_id": "centos",
    "os_version_id": "9",
    "os_version": "9",
    "backtrace": [
        "/lib64/libc.so.6(+0x3e6f0) [0x7f15c2a3e6f0]",
        "(EpollDriver::event_wait(std::vector<FiredFileEvent, std::allocator<FiredFileEvent> >&, timeval*)+0x58) [0x55b1f6643948]",
        "(EventCenter::process_events(unsigned int, std::chrono::duration<unsigned long, std::ratio<1l, 1000000000l> >*)+0x106) [0x55b1f663df76]",
        "ceph-osd(+0xb97966) [0x55b1f663e966]",
        "/lib64/libstdc++.so.6(+0xdbad4) [0x7f15c2edbad4]",
        "/lib64/libc.so.6(+0x89c52) [0x7f15c2a89c52]",
        "/lib64/libc.so.6(+0x10ec80) [0x7f15c2b0ec80]"
    ]
}
</pre>

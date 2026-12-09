A 4K random write scenario in a single-node full SSD cephfs will cause the OSD memory space to grow indefinitely and system  OOM.

According to our analysis, it can be seen from the system that mempool reaches 8G, but actually cache_size: 1020054730 kv_alloc: 268435456 kV_used: 74407616 meta_alloc: 675282944 Meta_used: 107497683 Data_alloc: 67108864 data_used: 0
*At present,it is not clear who USES the remaining 6G space.*

【data loading】
8 clients, each client configuration as bellow:
fio -directory=/tmp/ec_cifs/  -direct=1 -iodepth=1 -ioengine=libaio -thread -numjobs=64 -rw=randwrite -size=100G  -runtime=300 -fallocate=none -group_reporting -name=4k_write_random=1_1024threads_`hostname` -bs=4k

【Node physical config】
   A single node and include 24 SSD disks, total mem 125G, 2G of space is allocated per disk(osd_memory_target=2147483648).

   [root@node200 ~]# free -h
                  total        used        free      shared  buff/cache   available
   Mem:           125G         18G         87G        658M         19G        104G
   Swap:            0B          0B          0B
 
【ceph config】
ceph config file:
bluestore_cache_autotune": "true",
"bluestore_cache_autotune_interval": "5.000000",
"bluestore_cache_kv_ratio": "0.200000",
"bluestore_cache_meta_ratio": "0.800000",
"bluestore_cache_size": "0",
"bluestore_cache_size_hdd": "1073741824",
"bluestore_cache_size_ssd": "3221225472",
"bluestore_cache_trim_interval": "0.050000",
"bluestore_cache_trim_max_skip_pinned": "64",
osd_memory_cache_resize_interval =1.0
"osd_memory_target": "2147483648"
"osd_memory_target_cgroup_limit_ratio": "0.800000",
"bluestore_rocksdb_options": "compression=kNoCompression,max_write_buffer_number=32,min_write_buffer_number_to_merge=2,recycle_log_file_num=4,write_buffer_size=536870912,writable_file_max_buffer_size=0,compaction_readahead_size=2097152",


【run before osd mem】 osd mem is up to 1G.
top - 19:24:20 up  2:45,  7 users,  load average: 4.57, 5.16, 7.69
Tasks: 758 total,   4 running, 397 sleeping,   0 stopped,   3 zombie
%Cpu(s):  3.6 us,  4.6 sy,  0.0 ni, 90.7 id,  1.0 wa,  0.0 hi,  0.1 si,  0.0 st
KiB Mem : 13173620+total, 91182504 free, 19820964 used, 20732744 buff/cache
KiB Swap:        0 total,        0 free,        0 used. 10999477+avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND                                          
   3793 ceph      20   0 1250672 239248  13572 S   1.7  0.2  10:31.82 ceph-mgr                                         
2613446 ceph      20   0 1225696 345268  34060 S   0.7  0.3   0:06.67 ceph-osd                                         
2613586 ceph      20   0 1495700 613356  34320 S   0.7  0.5   0:22.83 ceph-osd                                         
   3625 ceph      20   0  752324 252512  15644 S   0.3  0.2   2:33.37 ceph-mon                                         
2613029 ceph      20   0 2452828 1.503g  34356 S   0.3  1.2   1:57.93 ceph-osd                                         
2613387 ceph      20   0 1244060 358188  33760 S   0.3  0.3   0:07.90 ceph-osd                                         
2613414 ceph      20   0 1247464 366336  33480 S   0.3  0.3   0:08.59 ceph-osd                                         
2613417 ceph      20   0 1220576 340036  33340 S   0.3  0.3   0:07.65 ceph-osd                                         
2613430 ceph      20   0 1263524 377076  33204 S   0.3  0.3   0:08.01 ceph-osd



【run after osd mem】 osd mem is up to 8G.
top - 19:37:57 up  2:59,  7 users,  load average: 68.90, 20.29, 11.01
Tasks: 754 total,   6 running, 393 sleeping,   0 stopped,   3 zombie
%Cpu(s): 52.2 us, 29.4 sy,  0.0 ni,  0.9 id,  7.9 wa,  0.0 hi,  9.6 si,  0.0 st
KiB Mem : 13173620+total, 33345848 free, 72141024 used, 26249340 buff/cache
KiB Swap:        0 total,        0 free,        0 used. 54638116 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND                                          
2613029 ceph      20   0 7823372 7.479g  34612 S 342.8  5.2   3:28.60 ceph-osd                                         
2613850 ceph      20   0 6522456 9.347g  34428 S 337.5  4.3   2:11.97 ceph-osd                                         
2613808 ceph      20   0 7243444 8.882g  34712 S 329.6  4.7   2:13.12 ceph-osd                                         
2613787 ceph      20   0 6654084 9.370g  34644 S 305.9  4.3   2:05.99 ceph-osd                                         
2613858 ceph      20   0 5499624 7.271g  34388 S 276.6  3.4   2:07.11 ceph-osd                                         
2613802 ceph      20   0 5949948 6.712g  34232 S 275.3  3.8   2:01.89 ceph-osd                                         
2613856 ceph      20   0 7289896 8.449g  34484 S 269.4  4.3   1:58.32 ceph-osd                                         
2613813 ceph      20   0 5985556 7.277g  34652 S 264.5  3.4   2:17.43 ceph-osd                                         
2613717 ceph      20   0 5596584 9.222g  34584 S 264.1  3.4   2:10.22 ceph-osd                                         
2613851 ceph      20   0 7628248 8.274g  34672 S 240.1  5.0   1:53.80 ceph-osd                                         
2613741 ceph      20   0 6179744 8.043g  34508 S 199.0  4.0   1:44.97 ceph-osd

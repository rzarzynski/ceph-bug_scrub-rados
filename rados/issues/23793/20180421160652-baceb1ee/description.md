After 26GB data is written, ceph-osd's memory(rss) reached 10+GB.

The objectstore backed is *KStore*. master branch(201064a9aad19f8897968a35c46c378875721c5).

https://github.com/ceph/ceph/pull/21487 must be applied to support rocksdb statistics.

h2. how to reproduce this problem

<pre><code class="text">
  # mkfs.xfs /dev/xvdb1                                                                                
  # mount /dev/xvdb1 /var/lib/ceph/osd/ceph-0/                                                         
  # df -hl | grep xvdb1                                                                                
  /dev/xvdb1       50G   33M   50G   1% /home/ubuntu/work/osd  
</code></pre>

h2. enable rocksdb perf

<pre><code class="text">
  rocksdb_perf = true                                                                               
  rocksdb_collect_memory_stats = true 
</code></pre>

h2. set up the test cluster

<pre><code class="text">
# CEPH_NUM_MON=1 CEPH_NUM_OSD=1 CEPH_NUM_MDS=0 CEPH_NUM_MGR=1  CEPH_NUM_RGW=0 ../src/vstart.sh  -n -X -l -K --kstore_path /var/lib/ceph/osd/ceph-0
</code></pre>

h2. create datapool

<pre><code class="text">
# ./bin/ceph -c ceph.conf osd pool create datapool 512 512 replicated  replicated_rule
</code></pre>

h2. check the cluster's space

<pre><code class="text">
  # ceph -c ceph.conf df                                                                            
  GLOBAL:                                                                                           
      SIZE      AVAIL     RAW USED     %RAW USED                                                    
      50.0G     49.9G         107M          0.21                                                    
  POOLS:                                                                                            
      NAME         ID     USED     %USED     MAX AVAIL     OBJECTS                                  
      datapool     1         0         0         49.4G           0  
</code></pre>

h2. record ceph-osd's memery history

<pre><code class="text">
  # ps aux | grep ceph-osd                                                                          
  # top -b -p 21406 > trace/k.top 2>&1 & 
</code></pre>

h2. kick off the stress test
<pre><code class="text">
  # rados bench -p datapool -b 1024 -t 256 5000 write -c ceph.conf --no-cleanup > trace/1k.stress 2>&1 &
  ...                                                                                               
  Total time run:         5000.16                                                                   
  Total writes made:      27272081                                                                  
  Write size:             1024                                                                      
  Object size:            1024                                                                      
  Bandwidth (MB/sec):     5.32641                                                                   
  Stddev Bandwidth:       1.95517                                                                   
  Max bandwidth (MB/sec): 13.5996                                                                   
  Min bandwidth (MB/sec): 0.714844                                                                  
  Average IOPS:           5454                                                                      
  Stddev IOPS:            2002                                                                      
  Max IOPS:               13926                                                                     
  Min IOPS:               732                                                                       
  Average Latency(s):     0.0469346                                                                 
  Stddev Latency(s):      0.0624825                                                                 
  Max latency(s):         0.972668                                                                  
  Min latency(s):         0.00261732 
</code></pre>

h2. check cluster's space after bench finished

<pre><code class="text">
  #ceph -c ceph.conf df                                                                             
  GLOBAL:                                                                                           
      SIZE      AVAIL     RAW USED     %RAW USED                                                    
      50.0G     9.53G        40.4G         80.93                                                    
  POOLS:                                                                                            
      NAME         ID     USED      %USED     MAX AVAIL     OBJECTS                                 
      datapool     1      26.0G     74.23         9.03G     27272082  
</code></pre>

h2. memory consumed by rocksdb

<pre><code class="text">
  // 178M                                                                                           
  AWS#./bin/ceph daemon /tmp/ceph-asok.tdZJMs/osd.0.asok dump_objectstore_kv_stats                  
  {                                                                                                 
      "block_cache_usage": "129260760",                                                             
      "block_cache_pinned_blocks_usage": "3297442",                                                 
      "rocksdb_memtable_usage": "45703896",                                                         
      "rocksdb_index_filter_blocks_usage": "0"                                                      
  } 
</code></pre>

h2. show mempool statistic

<pre><code class="text">
  // 1G                                                                                             
  #./bin/ceph daemon /tmp/ceph-asok.tdZJMs/osd.0.asok dump_mempools                                 
  {                                                                                                 
      "mempool": {                                                                                  
          "by_pool": {                                                                              
              "bloom_filter": {                                                                     
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_alloc": {                                                                  
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_cache_data": {                                                             
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_cache_onode": {                                                            
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_cache_other": {                                                            
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_fsck": {                                                                   
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_txc": {                                                                    
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_writing_deferred": {       
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluestore_writing": {                                                                
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "bluefs": {                                                                           
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "buffer_anon": {                                                                      
                  "items": 1047573,                                                                 
                  "bytes": 179203863                                                                
              },                                                                                    
              "buffer_meta": {                                                                      
                  "items": 1,                                                                       
                  "bytes": 64                                                                       
              },                                                                                    
              "osd": {                                                                              
                  "items": 512,                                                                     
                  "bytes": 6438912                                                                  
              },                                                                                    
              "osd_mapbl": {                                                                        
                  "items": 4,                                                                       
                  "bytes": 16096                                                                    
              },                                                                                    
              "osd_pglog": {                                                                        
                  "items": 3098694,                                                                 
                  "bytes": 872768320                                                                
              },                                                                                    
              "osdmap": {                                                                           
                  "items": 73,                                                                      
                  "bytes": 15216                                                                    
              },                                
              "osdmap_mapping": {                                                                   
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "pgmap": {                                                                            
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "mds_co": {                                                                           
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "unittest_1": {                                                                       
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              },                                                                                    
              "unittest_2": {                                                                       
                  "items": 0,                                                                       
                  "bytes": 0                                                                        
              }                                                                                     
          },                                                                                        
          "total": {                                                                                
              "items": 4146857,                                                                     
              "bytes": 1058442471                                                                   
          }                                                                                         
      }                                                                                             
  }                     
</code></pre>

h2. check ceph-osd's memory:

<pre><code class="text">
  // 10.5GB                                                                                         
  #./bin/ceph tell osd.0 heap stats -c ceph.conf                                                    
  osd.0 tcmalloc heap stats:------------------------------------------------                        
  MALLOC:    *11040628704 (10529.2 MiB)* Bytes in use by application                                  
  MALLOC: +            0 (    0.0 MiB) Bytes in page heap freelist                                  
  MALLOC: +     89499832 (   85.4 MiB) Bytes in central cache freelist                              
  MALLOC: +      5579312 (    5.3 MiB) Bytes in transfer cache freelist                             
  MALLOC: +     23680312 (   22.6 MiB) Bytes in thread cache freelists                              
  MALLOC: +     46919840 (   44.7 MiB) Bytes in malloc metadata                                     
  MALLOC:   ------------                                                                            
  MALLOC: =  11206308000 (10687.2 MiB) Actual memory used (physical + swap)                         
  MALLOC: +    368549888 (  351.5 MiB) Bytes released to OS (aka unmapped)                          
  MALLOC:   ------------                                                                            
  MALLOC: =  11574857888 (11038.6 MiB) Virtual address space used                                   
  MALLOC:                                                                                           
  MALLOC:         703421              Spans in use                                                  
  MALLOC:             47              Thread heaps in use                                           
  MALLOC:           8192              Tcmalloc page size                                            
  ------------------------------------------------                                                  
  Call ReleaseFreeMemory() to release freelist memory to the OS (via madvise()).                    
  Bytes released to the OS take up virtual address space but no physical memory.   
</code></pre>

**10.5G - 0.17G = 10+G, I don't know who takes away 10+GB memory**

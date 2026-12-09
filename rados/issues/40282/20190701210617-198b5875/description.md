Hi,

We use centralized ceph management for mantain our conf.

ceph version 14.2.1 (d555a9489eb35f84f2e1ef49b77e19da9d113972) nautilus (stable)

As image show, monitor got a storm of failed to set. 

!https://gyazo.com/5b16e7241528ad971ad74baa9914492f!

<pre><code class="text">
ceph config dump
WHO                       MASK          LEVEL    OPTION                                VALUE                                                                                                                                                                                                                        RO
global                                  advanced auth_client_required                  cephx                                                                                                                                                                                                                        *
global                                  advanced auth_cluster_required                 cephx                                                                                                                                                                                                                        *
global                                  advanced auth_service_required                 cephx                                                                                                                                                                                                                        *
global                                  advanced cluster_network                       172.16.1.0/24                                                                                                                                                                                                                *
global                                  advanced debug_auth                            0/0                                                                                                                                            
global                                  advanced debug_bluefs                          0/0                                                                                                                                            
global                                  advanced debug_bluestore                       0/0                                                                                                                                            
global                                  advanced debug_journal                         0/0                                                                                                                                            
global                                  advanced debug_ms                              0/0                                                                                                                                            
global                                  advanced debug_osd                             0/0                                                                                                                                            
global                                  advanced debug_rgw                             1/1                                                                                                                                            
global                                  advanced debug_rocksdb                         0/0                                                                                                                                            
global                                  basic    fsid                                  e1ee8086-7cce-43fd-a252-3d677af22428                                                                                                                                                                                         *
global                                  basic    mon_host                              [v2:172.16.2.5:3300/0,v1:172.16.2.5:6789/0] [v2:172.16.2.10:3300/0,v1:172.16.2.10:6789/0] [v2:172.16.2.1                                 1:3300/0,v1:172.16.2.11:6789/0] [v2:172.16.2.12:3300/0,v1:172.16.2.12:6789/0] *
global                                  advanced osd_pool_default_min_size             1                                                                                                                                              
global                                  advanced osd_pool_default_pg_autoscale_mode    warn                                                                                                                                                                                                                         *
global                                  advanced osd_pool_default_pg_num               1024                                                                                                                                           
global                                  advanced osd_pool_default_pgp_num              1024                                                                                                                                           
global                                  advanced osd_pool_default_size                 2                                                                                                                                              
global                                  advanced osd_scrub_begin_hour                  18                                                                                                                                             
global                                  advanced osd_scrub_during_recovery             false                                                                                                                                          
global                                  advanced osd_scrub_end_hour                    6                                                                                                                                              
global                                  advanced osd_scrub_load_threshold              0.550000                                                                                                                                       
global                                  advanced public_network                        172.16.2.0/24           

more...
</code></pre>
 

I dont know if this information must be only show one time but looks like is always trying to change.

Thanks for all!

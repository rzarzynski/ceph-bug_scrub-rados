i have a 5 node ceph 11.2.0 cluster with 335 osds. Each OSD is a 4TB HDD. It has one EC 4+1 pool.

Due to high storage in the cluster, I did a "ceph osd reweight" on the OSD which had was in near-full state. I gradually reduced the weight from 1 to 0.93. After that, we noticed that the pool's MAX AVAIL value had dropped by ~40TB. 
I understand that reweighting the OSDs will affect the available storage values. But i am not sure if it is normal to see a high drop since the OSD that i re-weighted was only of 4TB? Wouldn't the drop be lesser/equal to 4TB or is that not the correct calculation?
Is there any other information i should add?

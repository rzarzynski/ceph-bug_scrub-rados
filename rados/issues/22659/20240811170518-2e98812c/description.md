Observation:
--------------
Before setting the value of "hit_set_count" Ceph health was OK but after configuring the negative value to hit_set_count, the ceph-mon daemon getting crashed and ceph is hunting for a new mon in the cluster.

Execution Steps:
------------------
# ceph osd pool create cold-storage 16 16
# ceph osd pool create hot-stoarage 16 16 
# ceph osd tier cache-mode hot-storage writeback
# ceph osd tier set-overlay cold-storage hot-storage
# ceph health
# ceph osd pool set hot-storage hit_set_count -1

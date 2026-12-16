Hi all,

I build a ceph cluster on a single host, with 1 mon, 3 osds. One osd created on a file path, two osds created on two hdd partion(1.8T, 1.9T) seperately.

Cluster health status is good, but rados df shows the total capacity is 30G.

<pre>
# rados df
POOL_NAME USED OBJECTS CLONES COPIES MISSING_ON_PRIMARY UNFOUND DEGRADED RD_OPS RD   WR_OPS WR   
backups      0       0      0      0                  0       0        0      0    0      0    0 
vms          0       0      0      0                  0       0        0      0    0      0    0 
volumes    363      11      0     11                  0       0        0   2411 303k     14 8192 

total_objects    11
total_used       3234M
total_avail      27485M
total_space      30720M
</pre>

<pre>
# ceph df
GLOBAL:
    SIZE       AVAIL      RAW USED     %RAW USED 
    30720M     27485M        3234M         10.53 
POOLS:
    NAME        ID     USED     %USED     MAX AVAIL     OBJECTS 
    volumes     4       363         0        16878M          11 
    vms         5         0         0        16878M           0 
    backups     6         0         0        16878M           0
</pre>

<pre>
# ceph osd status
+----+------------+-------+-------+--------+---------+--------+---------+
| id |    host    |  used | avail | wr ops | wr data | rd ops | rd data |
+----+------------+-------+-------+--------+---------+--------+---------+
| 0  | controller | 1135M | 9602M |    0   |     0   |    0   |     0   |
| 1  |            | 1120M | 9616M |    0   |     0   |    0   |     0   |
| 2  |            | 1136M | 9601M |    0   |     0   |    0   |     0   |
+----+------------+-------+-------+--------+---------+--------+---------+
</pre>
Can any one figure out what may the problem be? Thanks in advance~

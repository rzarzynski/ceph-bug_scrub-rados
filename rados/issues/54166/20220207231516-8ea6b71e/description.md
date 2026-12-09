Configure osd_op_num_shards_ssd=8 or osd_op_num_threads_per_shard_ssd=8 in ceph.config, use ceph daemin osd.x config show to check that the configuration is successful.

Use the fio command (fio -direct=1 -iodepth=64 -rw=randwrite -ioengine=libaio -bs=4k -size=100G -numjobs=32 -runtime=60 -group_reporting -filename=/dev/rbd0 -name=Rand_Write_Testing ) 

The cpu usage of the osd process will not exceed 200% when stress testing the rbd device
,top -H -p ceph-osd.pid -n 1|grep tp_osd_tp long-term observation also has a maximum of one thread

Configure osd_op_num_shards=8, the cpu usage rate of osd process can reach 800%, and the crush_class of osd is SSD

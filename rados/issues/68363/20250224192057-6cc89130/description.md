1. mon.c calling election cause to mon.d exit
<pre>
2024-09-28T09:53:14.704+0000 7f94b203b700  0 log_channel(cluster) log [INF] : mon.c calling monitor election
2024-09-28T09:53:14.704+0000 7f94b203b700  5 paxos.0).electionLogic(155) start -- can i be leader?
2024-09-28T09:53:14.704+0000 7f94b203b700  1 paxos.0).electionLogic(155) init, last seen epoch 155, mid-election, bumping
2024-09-28T09:53:14.706+0000 7f94b203b700  1 mon.c@0(electing) e8 collect_metadata :  no unique device id for : fallback method has no model nor serial'
2024-09-28T09:53:14.717+0000 7f94b203b700  5 mon.c@0(electing).elector(157) handle_ack from mon.2
2024-09-28T09:53:14.717+0000 7f94b203b700  5 mon.c@0(electing).elector(157)  so far i have { mon.0: features 4540138314316775423 mon_feature_t([kraken,luminous,mimic,osdmap-prune,nautilus,octopus,pacific,elector-pinging]) }
2024-09-28T09:53:19.706+0000 7f94b4840700  5 paxos.0).electionLogic(157) election period ended
2024-09-28T09:53:19.706+0000 7f94b4840700  5 paxos.0).electionLogic(157) I win! acked_me=0,2
2024-09-28T09:53:19.706+0000 7f94b4840700  0 log_channel(cluster) log [INF] : mon.c is new leader, mons c,e in quorum (ranks 0,2)

2024-09-28T09:53:19.722+0000 7f94b0838700  0 log_channel(cluster) log [DBG] : fsmap
2024-09-28T09:53:19.722+0000 7f94b0838700  0 log_channel(cluster) log [DBG] : osdmap e6044: 18 total, 18 up, 18 in
2024-09-28T09:53:19.722+0000 7f94b0838700  0 log_channel(cluster) log [DBG] : mgrmap e29: a(active, since 6M)
2024-09-28T09:53:19.722+0000 7f94b0838700  0 log_channel(cluster) log [WRN] : Health check failed: 1/3 mons down, quorum c,e (MON_DOWN)
</pre>
2. some osd marked dowm after 30min.
<pre>
2024-09-28T10:23:22.998+0000 7f94b4840700  1 mon.c@0(leader).osd e6044 _set_new_cache_sizes cache_size:1020054731 inc_alloc: 71303168 full_alloc: 96468992 kv_alloc: 847249408
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.0 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.0 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.1 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.1 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.3 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.3 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.5 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.5 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.7 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.7 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.8 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.8 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.9 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.9 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.12 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.12 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.14 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.14 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  0 log_channel(cluster) log [INF] : osd.16 marked down after no beacon for 900.182985 seconds
2024-09-28T10:23:22.998+0000 7f94b4840700 -1 mon.c@0(leader).osd e6044 no beacon from osd.16 since 2024-09-28T10:08:22.815623+0000, 900.182985 seconds ago.  marking down
2024-09-28T10:23:22.998+0000 7f94b4840700  1 mon.c@0(leader).osd e6044 do_prune osdmap full prune enabled
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.0 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.1 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.3 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.5 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.7 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.8 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.9 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.12 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.14 DOWN
2024-09-28T10:23:23.000+0000 7f94b4840700  2 mon.c@0(leader).osd e6044  osd.16 DOWN
</pre>
3. 15m after the new leader is announced, the report time for these OSDs is set to 10:08:22. That is to say, after the new leader was announced, new leader have not received beacon messages from these OSDs. After another 15m, the leader will mark these OSDs as down.

4. During these 30 minutes, client IO is normal until the leader marks them as down. Due to two replica missing, client IO hang.

5. ceph cluster topology during health:
<pre>
# ceph osd tree
ID  CLASS  WEIGHT    TYPE NAME               STATUS  REWEIGHT  PRI-AFF
-1         62.87558  root default
-5         20.95853      host node06-dlct03
 1    ssd   3.49309          osd.1               up   1.00000  1.00000
 3    ssd   3.49309          osd.3               up   1.00000  1.00000
 5    ssd   3.49309          osd.5               up   1.00000  1.00000
 7    ssd   3.49309          osd.7               up   1.00000  1.00000
 9    ssd   3.49309          osd.9               up   1.00000  1.00000
12    ssd   3.49309          osd.12              up   1.00000  1.00000
-3         20.95853      host node07-dlct03
 0    ssd   3.49309          osd.0               up   1.00000  1.00000
 2    ssd   3.49309          osd.2               up   1.00000  1.00000
 4    ssd   3.49309          osd.4               up   1.00000  1.00000
 6    ssd   3.49309          osd.6               up   1.00000  1.00000
 8    ssd   3.49309          osd.8               up   1.00000  1.00000
11    ssd   3.49309          osd.11              up   1.00000  1.00000
-7         20.95853      host node08-dlct03
10    ssd   3.49309          osd.10              up   1.00000  1.00000
13    ssd   3.49309          osd.13              up   1.00000  1.00000
14    ssd   3.49309          osd.14              up   1.00000  1.00000
15    ssd   3.49309          osd.15              up   1.00000  1.00000
16    ssd   3.49309          osd.16              up   1.00000  1.00000
17    ssd   3.49309          osd.17              up   1.00000  1.00000
</pre>

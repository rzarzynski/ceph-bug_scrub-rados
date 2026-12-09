Hi guys, 
we had planned DC outage and we set noout and norebalance flags on our Ceph Quincy 17.2.7 cluster with DC as failure domain, balancer with upmap and perfectly balanced. Cluster has 1431 OSDs, 2 mons and 1 mgr in each DC. 
After our DC goes down we had a lot of inactive PGs because balancer started to move PGs. 
Our active MGR was placed in DC that had planned outage. According logs our DC goes down at 10:01 and MGR from another DC took over active state. At 10:02 balancer started with moving PGs.

Fragments of logs are below:

* mgr1 in DC with outage:

  * mgr log
<pre>
2024-06-25T10:00:32.757+0200 7f30b3f8a700  0 ms_deliver_dispatch: unhandled message 0x55ff96a72420 mon_map magic: 0 v1
from mon.5 v2:10.255.28.16:3300/0
2024-06-25T10:00:36.085+0200 7f30b3f8a700  0 client.0 ms_handle_reset on v2:10.255.28.16:3300/0
2024-06-25T10:00:36.085+0200 7f30b3f8a700  0 client.0 ms_handle_reset on v2:10.255.28.16:3300/0
2024-06-25T10:00:36.173+0200 7f30b3f8a700  0 ms_deliver_dispatch: unhandled message 0x55ff96a72420 mon_map magic: 0 v1 from mon.1 v2:10.255.23.16:3300/0
2024-06-25T10:00:41.005+0200 7f30b3f8a700  0 client.0 ms_handle_reset on v2:10.255.23.16:3300/0
2024-06-25T10:00:41.005+0200 7f30b3f8a700  0 client.0 ms_handle_reset on v2:10.255.23.16:3300/0
2024-06-25T10:00:41.045+0200 7f30b3f8a700  0 ms_deliver_dispatch: unhandled message 0x55ff96a738c0 mon_map magic: 0 v1 from mon.5 v2:10.255.28.16:3300/0
</pre>

* from mgr that took over the activ state:

  * journal log
  <pre>
Jun 25 10:00:20 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:20] ENGINE Bus STOPPING
Jun 25 10:00:25 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:25] ENGINE HTTP Server cherrypy._cpwsgi_server.CP>
Jun 25 10:00:25 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:25] ENGINE Stopped thread '_TimeoutMonitor'.
Jun 25 10:00:25 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:25] ENGINE Bus STOPPED
Jun 25 10:00:25 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:25] ENGINE Bus STARTING
Jun 25 10:00:25 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:25] ENGINE Started monitor thread '_TimeoutMonito>
Jun 25 10:00:26 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:26] ENGINE Serving on http://:::9283
Jun 25 10:00:26 tt4-tvmc1.an.iszn.cz ceph-mgr[1637388]: [25/Jun/2024:10:00:26] ENGINE Bus STARTED
  </pre>

  * mgr log
<pre>
2024-06-25T10:01:05.247+0200 7f05130cb700  0 [balancer INFO root] prepared 100/100 changes
2024-06-25T10:01:05.247+0200 7f05130cb700  0 log_channel(balancer) log [INF] : prepared 100/100 changes
2024-06-25T10:01:05.251+0200 7f05130cb700  0 [balancer INFO root] Executing plan auto_2024-06-25_08:01:02
2024-06-25T10:01:05.251+0200 7f05130cb700  0 log_channel(balancer) log [INF] : Executing plan auto_2024-06-25_08:01:02
</pre>

* monitor log - flags were set before outage:
<pre>
2024-06-25T09:52:10.914+0200 7fd097a16700  0 log_channel(cluster) log [WRN] : Health check update: noout,norebalance flag(s) set (OSDMAP_FLAGS)
</pre>


We had planned DC outages in the past and this didn't happen. 
Let me know if you need more details.

Thank you!

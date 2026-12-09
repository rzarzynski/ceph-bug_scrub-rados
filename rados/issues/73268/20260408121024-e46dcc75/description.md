Hello. I'm testing ceph cluster robustness to various shutdown / power failures conditions (my usecase is to use small ceph clusters for autonomous edge systems with periodic maintenance. Therefore, I expect the cluster to have decent robustness regarding shutdown/startup and self-healing as there will be no human operator most of the time).

My use case is as follow:

- 3 chassis, containing 2 servers, with 9 osd per server
- erasure coding k=4, m=2, with a chunk per server
- min_size set to 4
- a cephfs uses a few erasure coding 4+2 pools for data storage (and a replicated pool for meta-data).
- the cluster is in state HEALTH_OK before all shutdowns.


During a test, at boot, I had one osd down (osd.20). The osd had two slow ops related to the meta-data replicated pool. According to logs, the osd has been marked out because it was down for more than 600 seconds (note: the osd process was still running. I guess it was irresponsive. See osd20.logs.bz2 if further informations are needed).

Due to this osd being down, the cluster reports 75 pgs down / inactive (all those pgs are related to EC pools).

All those pgs are related to EC pools, and had osd.20 in their acting set. According to my erasure code profile definition and the min_size set to 4, I wasn't expecting the pg to be down.

I was expecting something along the lines of:

- active+undersized,
- then electing a new osd to replace osd.20,
- then a bit of active+peering,
- then going back to active+clean.

This is what I can observe on the down pgs (ceph pg query):

(see pg_5.76: all concerned pgs have similar failure)

- the acting set has been updated, and osd.20 is replaced.
- osd.20 is listed in recovery_state.past_intervals, as expected.
- the recovery state has this comment: "not enough up instances of this PG to go active". According to EC 4+2 and min_size set to 4, I don't understand why I have this message with a new acting set of 6 up and acting osds.
- the pg is declared "blocked" due to "peering is blocked due to down osds". The "down_osds_we_would_probe" contains osd.20. probing_osds list is (0,7,9,15,17,45). With EC 4+2 and only one part missing, we should be able to reconstruct the missing part without querying osd 20.
- a comment suggests that starting or marking as lost the osd may let the cluster proceed.

When restarting osd.20, down pgs switch back immediately to active+clean. I may miss something, but from my point of view, this manual operation should not have been necessary for the pg to stay active and go back to active+clean state. The cluster should be able to maintain operations with osd.20 down.

From what I can see with my test, this issue is systematic when an osd is down at start up. If I kill an osd during operations (after boot), I don't observe the issue.

note: this issue seems related to #65008, except in my case, setting osd_async_recovery_min_cost to a high value as suggested in #62338 doesn't solve the issue.

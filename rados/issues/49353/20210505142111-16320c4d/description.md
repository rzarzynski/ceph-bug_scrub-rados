Hi, 

We recently see some random OSDs being marked as down status with the below message on one of our Nautilus clusters. There were no big activities being done at the time; only some minimal constant write and read traffic that was ongoing in the cluster. 

ceph.log-20201212.gz:2020-12-11 21:57:34.845446 mon.cn1 (mon.0) 113050 : cluster [INF] osd.266 marked down after no beacon for 902.300583 seconds

But we have noticed that there is high cpu usage by the respective OSD process at the time it is marked down until we restart the OSD. Once we restart the OSD, cpu usage becomes less again (around 10%) and OSD is marked as up. We don't have any messages in the osd logs that could indicate why there is high cpu and if that is the cause for the issue. In fact, we dont have messages in the osd log from the time the osd went down until the time it was brought up. 


Environment -  5 node 14.2.2 nautilus with 60 OSDs each.  

Logs of one such failure attached.

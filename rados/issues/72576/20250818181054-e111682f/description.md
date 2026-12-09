# Recent Testing on Fresh host where no load... in Test environment
root@ceph-01:~# ceph config set client bdev_ioring true
root@ceph-01:~# ceph config set osd  bdev_ioring true
root@ceph-01:~# ceph -v
ceph version 19.2.2 (0eceb0defba60152a8182f7bd87d164b639885b8) squid (stable)
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2         up   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# systemctl list-units |grep -i osd
  ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service                                                  loaded active running   Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
root@ceph-01:~# ceph orch daemon restart osd.2
Scheduled to restart osd.2 on host 'ceph-01.tinihub.com'
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2         up   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# 

root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph orch daemon restart osd.2
Scheduled to restart osd.2 on host 'ceph-01.tinihub.com'
root@ceph-01:~# systemctl list-units |grep -i osd
  ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service                                                  loaded activating auto-restart Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
root@ceph-01:~# systemctl list-units |grep -i osd
  ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service                                                  loaded active running   Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# 


root@ceph-01:~# systemctl list-units |grep -i osd
  ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service                                                  loaded active running   Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
● ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service - Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
     Loaded: loaded (/etc/systemd/system/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@.service; enabled; vendor preset: enabled)
     Active: deactivating (stop-post) (Result: exit-code) since Wed 2025-08-13 21:38:40 UTC; 146ms ago
    Process: 11646 ExecStart=/bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.run (code=exited, status=1/FAILURE)
   Main PID: 11646 (code=exited, status=1/FAILURE); Control PID: 12198 (bash)
      Tasks: 7 (limit: 11593)
     Memory: 4.5M
        CPU: 395ms
     CGroup: /system.slice/system-ceph\x2d51b1bcd8\x2d3527\x2d11f0\x2db51b\x2ddd58cdde2818.slice/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
             ├─12198 /bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.poststop
             └─12240 /usr/bin/docker rm -f ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818-osd-2-deactivate

Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.548+0000 7fc5fec2a680 -1 bdev(0x55fdd2f0ae00 /var/lib/ceph/osd/ceph-2/block) open open g>
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680  1 bluestore(/var/lib/ceph/osd/ceph-2) read_meta_conf_check_env me>
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680  1 bdev(0x55fdd2f0ae00 /var/lib/ceph/osd/ceph-2/block) open path />
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680  1 bdev(0x55fdd2f0ae00 /var/lib/ceph/osd/ceph-2/block) open size 3>
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680  1 bdev(0x55fdd2f0ae00 /var/lib/ceph/osd/ceph-2/block) close
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680  1 bdev(0x55fdd2f0ae00 /var/lib/ceph/osd/ceph-2/block) open path />
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680 -1 bdev(0x55fdd2f0ae00 /var/lib/ceph/osd/ceph-2/block) open open g>
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680 -1 osd.2 0 OSD:init: unable to mount object store
Aug 13 21:38:40 ceph-01.tinihub.com bash[12098]: debug 2025-08-13T21:38:40.552+0000 7fc5fec2a680 -1  ** ERROR: osd init failed: (16) Device or resource busy
Aug 13 21:38:40 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Main process exited, code=exited, status=1/FAILURE
root@ceph-01:~# systemctl restart  ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
root@ceph-01:~# systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
● ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service - Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
     Loaded: loaded (/etc/systemd/system/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2025-08-13 21:38:49 UTC; 1s ago
   Main PID: 12328 (bash)
      Tasks: 10 (limit: 11593)
     Memory: 9.1M
        CPU: 120ms
     CGroup: /system.slice/system-ceph\x2d51b1bcd8\x2d3527\x2d11f0\x2db51b\x2ddd58cdde2818.slice/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
             ├─12328 /bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.run
             └─12346 /usr/bin/docker run --rm --ipc=host --stop-signal=SIGTERM --ulimit nofile=1048576 --net=host --entrypoint /usr/sbin/ceph-volume --privileged ->

Aug 13 21:38:49 ceph-01.tinihub.com systemd[1]: Started Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818.
Aug 13 21:38:50 ceph-01.tinihub.com bash[12346]: Running command: /usr/bin/ceph-authtool --gen-print-key
Aug 13 21:38:51 ceph-01.tinihub.com bash[12346]: Running command: /usr/bin/ceph-authtool --gen-print-key
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# 

CLI showing up but tree showing down.... 


# Now when disabling ioring it comes back... 
root@ceph-01:~# ceph config set cleint bdev_ioring false
Error EINVAL: unrecognized config target 'cleint'
root@ceph-01:~# ceph config set osd  bdev_ioring false
root@ceph-01:~# 
root@ceph-01:~# 
root@ceph-01:~# 
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# systemctl restart  ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
Job for ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service failed because the control process exited with error code.
See "systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service" and "journalctl -xeu ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service" for details.
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
× ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service - Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
     Loaded: loaded (/etc/systemd/system/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Wed 2025-08-13 21:39:52 UTC; 15s ago
    Process: 13729 ExecStart=/bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.run (code=exited, status=143)
    Process: 14743 ExecStop=/bin/bash -c bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.stop (code=exited, status=0/SUCCESS)
    Process: 14829 ExecStopPost=/bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.poststop (code=exited, status=0/SUCCESS)
   Main PID: 13729 (code=exited, status=143)
        CPU: 655ms

Aug 13 21:39:50 ceph-01.tinihub.com bash[14218]: debug 2025-08-13T21:39:50.270+0000 7f7d6b31d680  0 osd.2 515 load_pgs opened 182 pgs
Aug 13 21:39:50 ceph-01.tinihub.com bash[14218]: debug 2025-08-13T21:39:50.270+0000 7f7d6b31d680 -1 osd.2 515 log_to_monitors true
Aug 13 21:39:50 ceph-01.tinihub.com bash[14768]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818-osd-2
Aug 13 21:39:50 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Main process exited, code=exited, status=143/n/a
Aug 13 21:39:52 ceph-01.tinihub.com bash[14884]: Running command: /usr/sbin/cryptsetup remove YF8QeP-hAAy-QwT6-qcX3-jsOZ-Xe1A-x00YwE
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Failed with result 'exit-code'.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: Stopped Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Start request repeated too quickly.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Failed with result 'exit-code'.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: Failed to start Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818.
root@ceph-01:~# systemctl restart ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
Job for ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service failed because the control process exited with error code.
See "systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service" and "journalctl -xeu ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service" for details.
root@ceph-01:~# systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
× ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service - Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
     Loaded: loaded (/etc/systemd/system/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Wed 2025-08-13 21:39:52 UTC; 30s ago
    Process: 13729 ExecStart=/bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.run (code=exited, status=143)
    Process: 14743 ExecStop=/bin/bash -c bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.stop (code=exited, status=0/SUCCESS)
    Process: 14829 ExecStopPost=/bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.poststop (code=exited, status=0/SUCCESS)
   Main PID: 13729 (code=exited, status=143)
        CPU: 655ms

Aug 13 21:39:50 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Main process exited, code=exited, status=143/n/a
Aug 13 21:39:52 ceph-01.tinihub.com bash[14884]: Running command: /usr/sbin/cryptsetup remove YF8QeP-hAAy-QwT6-qcX3-jsOZ-Xe1A-x00YwE
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Failed with result 'exit-code'.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: Stopped Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Start request repeated too quickly.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Failed with result 'exit-code'.
Aug 13 21:39:52 ceph-01.tinihub.com systemd[1]: Failed to start Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818.
Aug 13 21:40:19 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Start request repeated too quickly.
Aug 13 21:40:19 ceph-01.tinihub.com systemd[1]: ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service: Failed with result 'exit-code'.
Aug 13 21:40:19 ceph-01.tinihub.com systemd[1]: Failed to start Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818.
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph orch daemon restart osd.2
Scheduled to restart osd.2 on host 'ceph-01.tinihub.com'
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2       down   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# systemctl status ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
● ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service - Ceph osd.2 for 51b1bcd8-3527-11f0-b51b-dd58cdde2818
     Loaded: loaded (/etc/systemd/system/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2025-08-13 21:40:46 UTC; 12s ago
   Main PID: 15158 (bash)
      Tasks: 10 (limit: 11593)
     Memory: 9.0M
        CPU: 269ms
     CGroup: /system.slice/system-ceph\x2d51b1bcd8\x2d3527\x2d11f0\x2db51b\x2ddd58cdde2818.slice/ceph-51b1bcd8-3527-11f0-b51b-dd58cdde2818@osd.2.service
             ├─15158 /bin/bash /var/lib/ceph/51b1bcd8-3527-11f0-b51b-dd58cdde2818/osd.2/unit.run
             └─16043 /usr/bin/docker run --rm --ipc=host --stop-signal=SIGTERM --ulimit nofile=1048576 --net=host --entrypoint /usr/bin/ceph-osd --privileged --gro>

Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.043+0000 7f2178a6c680  0 starting osd.2 osd_data /var/lib/ceph/osd/ceph-2 /var/lib/ceph/>
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.055+0000 7f2178a6c680  0 load: jerasure load: lrc
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.055+0000 7f2178a6c680  1 bdev(0x556cfd6dce00 /var/lib/ceph/osd/ceph-2/block) open path />
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.055+0000 7f2178a6c680  1 bdev(0x556cfd6dce00 /var/lib/ceph/osd/ceph-2/block) open size 3>
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.055+0000 7f2178a6c680  1 bluestore(/var/lib/ceph/osd/ceph-2) _set_cache_sizes cache_size>
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.055+0000 7f2178a6c680  1 bdev(0x556cfd6dce00 /var/lib/ceph/osd/ceph-2/block) close
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.351+0000 7f2178a6c680  1 bdev(0x556cfd6dce00 /var/lib/ceph/osd/ceph-2/block) open path />
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.351+0000 7f2178a6c680  1 bdev(0x556cfd6dce00 /var/lib/ceph/osd/ceph-2/block) open size 3>
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.351+0000 7f2178a6c680  1 bluestore(/var/lib/ceph/osd/ceph-2) _set_cache_sizes cache_size>
Aug 13 21:40:58 ceph-01.tinihub.com bash[16043]: debug 2025-08-13T21:40:58.351+0000 7f2178a6c680  1 bdev(0x556cfd6dce00 /var/lib/ceph/osd/ceph-2/block) close
root@ceph-01:~# ceph osd tree 
ID  CLASS  WEIGHT   TYPE NAME         STATUS  REWEIGHT  PRI-AFF
-1         0.08789  root default                               
-5         0.02930      host ceph-01                           
 2    hdd  0.02930          osd.2         up   1.00000  1.00000
-3         0.02930      host ceph-02                           
 1    hdd  0.02930          osd.1         up   1.00000  1.00000
-7         0.02930      host ceph-03                           
 0    hdd  0.02930          osd.0         up   1.00000  1.00000
root@ceph-01:~# 


####### On some production as below... 

# ceph health detail
HEALTH_WARN 4 osds down; 1 host (4 osds) down; Degraded data redundancy: 12998/38994 objects degraded (33.333%), 287 pgs degraded, 801 pgs undersized
[WRN] OSD_DOWN: 4 osds down
    osd.4 (root=default,host= host07n) is down
    osd.5 (root=default,host= host07n) is down
    osd.6 (root=default,host= host07n) is down
    osd.7 (root=default,host= host07n) is down
[WRN] OSD_HOST_DOWN: 1 host (4 osds) down
    host host07n (root=default) (4 osds) is down


# ceph orch ps |grep -v running.    ————> not showing anything down…. 
NAME                                   HOST                                PORTS             STATUS         REFRESHED  AGE  MEM USE  MEM LIM  VERSION    IMAGE ID      CONTAINER ID

# systemctl list-units |grep -i osd
  var-lib-ceph-osd-ceph\x2d4.mount                                                                      loaded active     mounted      /var/lib/ceph/osd/ceph-4
  var-lib-ceph-osd-ceph\x2d5.mount                                                                      loaded active     mounted      /var/lib/ceph/osd/ceph-5
  var-lib-ceph-osd-ceph\x2d6.mount                                                                      loaded active     mounted      /var/lib/ceph/osd/ceph-6
  var-lib-ceph-osd-ceph\x2d7.mount                                                                      loaded active     mounted      /var/lib/ceph/osd/ceph-7
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.4.service                                               loaded activating auto-restart Ceph osd.4 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.5.service                                               loaded activating auto-restart Ceph osd.5 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.6.service                                               loaded activating auto-restart Ceph osd.6 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.7.service                                               loaded activating auto-restart Ceph osd.7 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  system-ceph\x2dosd.slice                                                                              loaded active     active       Slice /system/ceph-osd
  ceph-osd.target                                                                                       loaded active     active       ceph target allowing to start/stop all ceph-osd@.service instances at once


Came to running ….. 

# systemctl list-units |grep -i osd
  var-lib-ceph-osd-ceph\x2d4.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-4
  var-lib-ceph-osd-ceph\x2d5.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-5
  var-lib-ceph-osd-ceph\x2d6.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-6
  var-lib-ceph-osd-ceph\x2d7.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-7
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.4.service                                               loaded active running   Ceph osd.4 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.5.service                                               loaded active running   Ceph osd.5 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.6.service                                               loaded active running   Ceph osd.6 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.7.service                                               loaded active running   Ceph osd.7 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  system-ceph\x2dosd.slice                                                                              loaded active active    Slice /system/ceph-osd
  ceph-osd.target                                                                                       loaded active active    ceph target allowing to start/stop all ceph-osd@.service instances at once

Failed ….. 

# systemctl list-units |grep -i osd
  var-lib-ceph-osd-ceph\x2d4.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-4
  var-lib-ceph-osd-ceph\x2d5.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-5
  var-lib-ceph-osd-ceph\x2d6.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-6
  var-lib-ceph-osd-ceph\x2d7.mount                                                                      loaded active mounted   /var/lib/ceph/osd/ceph-7
● ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.4.service                                               loaded failed failed    Ceph osd.4 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
● ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.5.service                                               loaded failed failed    Ceph osd.5 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
● ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.6.service                                               loaded failed failed    Ceph osd.6 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
● ceph-3b850efe-5dec-11f0-af3c-c1a764f7824e@osd.7.service                                               loaded failed failed    Ceph osd.7 for 3b850efe-5dec-11f0-af3c-c1a764f7824e
  system-ceph\x2dosd.slice                                                                              loaded active active    Slice /system/ceph-osd
  ceph-osd.target                                                                                       loaded active active    ceph target allowing to start/stop all ceph-osd@.service instances at once


##
below are the logs…. 

# zcat ceph-osd.*.log.1.gz |egrep -i "faile|error|down"
2025-07-11T17:57:27.303+0000 7f2aeacb4680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:27.303+0000 7f2aeacb4680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:27.303+0000 7f2aeacb4680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:27.303+0000 7f2aeacb4680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:27.303+0000 7f2aeacb4680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:27.303+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:27.303+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.307+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
Stalls(count): 0 level0_slowdown, 0 level0_slowdown_with_compaction, 0 level0_numfiles, 0 level0_numfiles_with_compaction, 0 stop for pending_compaction_bytes, 0 slowdown for pending_compaction_bytes, 0 memtable_compaction, 0 memtable_slowdown, interval 0 total count
2025-07-11T17:57:27.307+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.311+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:27.311+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.311+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:27.311+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.315+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:27.315+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.319+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:27.319+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.323+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:27.323+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.327+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:27.327+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.331+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:27.331+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.335+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:27.335+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.343+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:27.347+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:27.355+0000 7f2aeacb4680  1 freelist shutdown
2025-07-11T17:57:27.355+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:27.355+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:27.995+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:28.083+0000 7f2aeacb4680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:57:28.103+0000 7f2aeacb4680  0 bluestore(/var/lib/ceph/osd/ceph-4/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:57:28.487+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:28.487+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:28.783+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:29.559+0000 7f2aeacb4680  1 bluestore(/var/lib/ceph/osd/ceph-4/) _fsck_on_open <<<FINISH>>> with 0 errors, 0 warnings, 0 repaired, 0 remaining in 0.670384 seconds
2025-07-11T17:57:29.563+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:29.563+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:29.735+0000 7f2aeacb4680  1 freelist shutdown
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:30.155+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:30.227+0000 7f2aeacb4680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:57:30.227+0000 7f2aeacb4680  0 bluestore(/var/lib/ceph/osd/ceph-4/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:57:30.379+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:30.379+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:30.687+0000 7f2aeacb4680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:30.695+0000 7f2aeacb4680  3 rocksdb: [db/db_impl/db_impl_open.cc:1432] Failed to truncate log #4: IO error: No such file or directory: While open a file for appending: db.wal/000004.log: No such file or directory
2025-07-11T17:57:30.755+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:30.755+0000 7f2aeacb4680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:31.639+0000 7f2aeacb4680  1 freelist shutdown
2025-07-11T17:57:44.583+0000 7f214047d680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:44.583+0000 7f214047d680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:44.583+0000 7f214047d680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:44.583+0000 7f214047d680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:44.583+0000 7f214047d680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:44.583+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:44.583+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
Stalls(count): 0 level0_slowdown, 0 level0_slowdown_with_compaction, 0 level0_numfiles, 0 level0_numfiles_with_compaction, 0 stop for pending_compaction_bytes, 0 slowdown for pending_compaction_bytes, 0 memtable_compaction, 0 memtable_slowdown, interval 0 total count
2025-07-11T17:57:44.587+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:44.587+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.591+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:44.591+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.591+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:44.591+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.595+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:44.595+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.599+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:44.599+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.607+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:44.607+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.611+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:44.611+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.615+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:44.615+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.623+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:44.623+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:44.627+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:44.635+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:44.647+0000 7f214047d680  1 freelist shutdown
2025-07-11T17:57:44.647+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:44.647+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.183+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:45.183+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.187+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:45.187+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:45.267+0000 7f214047d680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:57:45.291+0000 7f214047d680  0 bluestore(/var/lib/ceph/osd/ceph-5/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:57:45.675+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:45.675+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:45.991+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:45.991+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:46.703+0000 7f214047d680  1 bluestore(/var/lib/ceph/osd/ceph-5/) _fsck_on_open <<<FINISH>>> with 0 errors, 0 warnings, 0 repaired, 0 remaining in 0.604180 seconds
2025-07-11T17:57:46.703+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:46.703+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:46.911+0000 7f214047d680  1 freelist shutdown
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:47.327+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:47.327+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:47.399+0000 7f214047d680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:57:47.399+0000 7f214047d680  0 bluestore(/var/lib/ceph/osd/ceph-5/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:57:47.579+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:47.579+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.863+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:57:47.863+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.867+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:57:47.867+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.867+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:57:47.867+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.867+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:57:47.867+0000 7f214047d680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:57:47.867+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:57:47.867+0000 7f214047d680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:57:47.871+0000 7f214047d680  3 rocksdb: [db/db_impl/db_impl_open.cc:1432] Failed to truncate log #4: IO error: No such file or directory: While open a file for appending: db.wal/000004.log: No such file or directory
2025-07-11T17:57:47.931+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:57:47.931+0000 7f214047d680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:57:48.731+0000 7f214047d680  1 freelist shutdown
2025-07-11T17:58:03.399+0000 7f082a781680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:03.399+0000 7f082a781680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:03.399+0000 7f082a781680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:03.399+0000 7f082a781680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:03.399+0000 7f082a781680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:03.399+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:03.399+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.403+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:03.403+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
Stalls(count): 0 level0_slowdown, 0 level0_slowdown_with_compaction, 0 level0_numfiles, 0 level0_numfiles_with_compaction, 0 stop for pending_compaction_bytes, 0 slowdown for pending_compaction_bytes, 0 memtable_compaction, 0 memtable_slowdown, interval 0 total count
2025-07-11T17:58:03.403+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:03.403+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.407+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:03.407+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.407+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:03.407+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.411+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:03.411+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.415+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:03.415+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.419+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:03.419+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.423+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:03.423+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.427+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:03.427+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:03.431+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:03.435+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:03.439+0000 7f082a781680  1 freelist shutdown
2025-07-11T17:58:03.439+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:03.439+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:04.055+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:04.055+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:04.127+0000 7f082a781680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:58:04.147+0000 7f082a781680  0 bluestore(/var/lib/ceph/osd/ceph-6/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:58:04.459+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:04.459+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:04.583+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:04.583+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:05.243+0000 7f082a781680  1 bluestore(/var/lib/ceph/osd/ceph-6/) _fsck_on_open <<<FINISH>>> with 0 errors, 0 warnings, 0 repaired, 0 remaining in 0.553290 seconds
2025-07-11T17:58:05.243+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:05.243+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:05.295+0000 7f082a781680  1 freelist shutdown
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:05.711+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:05.711+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:05.783+0000 7f082a781680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:58:05.783+0000 7f082a781680  0 bluestore(/var/lib/ceph/osd/ceph-6/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:58:05.935+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:05.935+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:06.247+0000 7f082a781680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:06.247+0000 7f082a781680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:06.255+0000 7f082a781680  3 rocksdb: [db/db_impl/db_impl_open.cc:1432] Failed to truncate log #4: IO error: No such file or directory: While open a file for appending: db.wal/000004.log: No such file or directory
2025-07-11T17:58:06.315+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:06.315+0000 7f082a781680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:07.251+0000 7f082a781680  1 freelist shutdown
2025-07-11T17:58:26.279+0000 7f058d726680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:26.279+0000 7f058d726680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:26.279+0000 7f058d726680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:26.279+0000 7f058d726680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:26.279+0000 7f058d726680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:26.279+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:26.279+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.283+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
Stalls(count): 0 level0_slowdown, 0 level0_slowdown_with_compaction, 0 level0_numfiles, 0 level0_numfiles_with_compaction, 0 stop for pending_compaction_bytes, 0 slowdown for pending_compaction_bytes, 0 memtable_compaction, 0 memtable_slowdown, interval 0 total count
2025-07-11T17:58:26.283+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.283+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:26.283+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.287+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:26.287+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.287+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:26.287+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.287+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:26.291+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.291+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:26.291+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.295+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:26.295+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.295+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:26.299+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.299+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:26.299+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.303+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:26.307+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:26.311+0000 7f058d726680  1 freelist shutdown
2025-07-11T17:58:26.311+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:26.311+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:26.943+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:26.943+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:27.023+0000 7f058d726680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:58:27.039+0000 7f058d726680  0 bluestore(/var/lib/ceph/osd/ceph-7/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:58:27.347+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:27.347+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:27.455+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:27.455+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:28.127+0000 7f058d726680  1 bluestore(/var/lib/ceph/osd/ceph-7/) _fsck_on_open <<<FINISH>>> with 0 errors, 0 warnings, 0 repaired, 0 remaining in 0.565725 seconds
2025-07-11T17:58:28.127+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:28.131+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:28.179+0000 7f058d726680  1 freelist shutdown
2025-07-11T17:58:28.579+0000 7f058d726680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:28.579+0000 7f058d726680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:28.579+0000 7f058d726680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:28.579+0000 7f058d726680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:28.579+0000 7f058d726680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:28.583+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:28.583+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:28.655+0000 7f058d726680  1 bluestore::NCB::__restore_allocator::Failed open_for_read with error-code -2
2025-07-11T17:58:28.655+0000 7f058d726680  0 bluestore(/var/lib/ceph/osd/ceph-7/) _init_alloc::NCB::restore_allocator() failed! Run Full Recovery from ONodes (might take a while) ...
2025-07-11T17:58:28.795+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:28.795+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:                         Options.error_if_exists: 0
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:                Options.max_bgerror_resume_count: 2147483647
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:            Options.bgerror_resume_retry_interval: 1000000
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:             Options.allow_data_in_errors: 0
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:             Options.avoid_flush_during_shutdown: 0
2025-07-11T17:58:29.103+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 0, name: default)
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.103+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 1, name: m-0)
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.103+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 2, name: m-1)
2025-07-11T17:58:29.103+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.103+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 3, name: m-2)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 4, name: p-0)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 5, name: p-1)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 6, name: p-2)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 7, name: O-0)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 8, name: O-1)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 9, name: O-2)
2025-07-11T17:58:29.107+0000 7f058d726680  4 rocksdb:          Options.level0_slowdown_writes_trigger: 20
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 10, name: L)
2025-07-11T17:58:29.107+0000 7f058d726680  2 rocksdb: [db/column_family.cc:578] Failed to register data paths of column family (id: 11, name: P)
2025-07-11T17:58:29.111+0000 7f058d726680  3 rocksdb: [db/db_impl/db_impl_open.cc:1432] Failed to truncate log #4: IO error: No such file or directory: While open a file for appending: db.wal/000004.log: No such file or directory
2025-07-11T17:58:29.171+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:496] Shutdown: canceling all background work
2025-07-11T17:58:29.171+0000 7f058d726680  4 rocksdb: [db/db_impl/db_impl.cc:704] Shutdown complete
2025-07-11T17:58:30.015+0000 7f058d726680  1 freelist shutdown



Regards
Dev

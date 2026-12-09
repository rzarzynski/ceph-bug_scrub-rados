Execution Steps
-----------------

1. Change the setting of "mon osd down out interval" in ceph.conf as per below
      mon osd down out interval = 1.1 
2. Restart Monitor
3. Stop the service of any OSD 
       # systemctl stop ceph-osd@2
4. Check the status of ceph
     # watch -s  

Observation:
---------------
Normally when we set the value to 0 then the "ceph -s" displays an warning message as " mon.ceph-server2 has mon_osd_down_out_interval set to 0"  

There should be an error handling in source code to show the warning regarding unexpected configured value.

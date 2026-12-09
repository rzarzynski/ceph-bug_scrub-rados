When filesystem gets filled up to 100% ceph-mon exits with zero code and systemd reports that everything is OK.

h3. Steps to reproduce:

* systemctl start ceph-mon@node1
* consume free space in root filesystem
* wait a minute
* free disk space back

h3. Expected behaviour:

* systemctl status ceph-mon@node1 | grep PID
Main PID: 19419 (code=exited, status=1/FAILURE)

h3. Actual behaviour:

Main PID: 19419 (code=exited, status=0/SUCCESS)

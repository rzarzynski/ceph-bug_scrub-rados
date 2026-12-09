Following the quick start guide I get at a point where the monitor is supposed to come up but it doesn't. It doesn't report why though.

I have no doubt that I did something wrong (ceph noob) and I have no doubt that I will fix it and debug it without external help. But it's really bad if the default setup isn't able to say why it doesn't work, don't you think?

```
$ systemctl status ceph-mon*
● ceph-mon@mo-378c784d4.service - Ceph cluster monitor daemon
   Loaded: loaded (/usr/lib/systemd/system/ceph-mon@.service; enabled; vendor preset: disabled)
   Active: activating (auto-restart) (Result: exit-code) since Thu 2018-06-28 08:33:44 UTC; 5s ago
  Process: 29954 ExecStart=/usr/bin/ceph-mon -f --cluster ${CLUSTER} --id %i --setuser ceph --setgroup ceph (code=exited, status=1/FAILURE)
 Main PID: 29954 (code=exited, status=1/FAILURE)

Jun 28 08:33:44 mo-378c784d4 systemd[1]: Unit ceph-mon@mo-378c784d4.service entered failed state.
Jun 28 08:33:44 mo-378c784d4 systemd[1]: ceph-mon@mo-378c784d4.service failed.
```

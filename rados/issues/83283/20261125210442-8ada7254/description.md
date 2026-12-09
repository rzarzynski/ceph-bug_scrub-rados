Ceph already has a command to show a history of config changes: "ceph config log".

This is a feature request to make the health status history persistent and implement a way to query the history of health alerts, e.g., via a new "ceph health log" command.

The source of this request comes indirectly from Ceph user+dev meeting, as a generalization of the "Regarding BLUESTORE_SLOW_OP_ALERT, is there a way to find which OSDs had slow ops using logs?" question asked by Joel Davidow.

The feature should be usable even for non-cephadm installs such as Proxmox. I think the .mgr pool is a good place for it.

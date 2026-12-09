Currently, we only warn the user about overlapping roots in mgr log.
Since there have been cases where the user filed a bug because their OSD spans across many crush hierarchy, we think that it is best to also propagate such warning in ceph -s as well.

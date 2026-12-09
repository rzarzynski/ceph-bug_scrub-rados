"ceph osd crush dump" will output a decompiled version of the crush map in a format of choice. It would be nice to be able to modify that using off-the shelf libraries of choice, and reinject it in the same format.

"ceph osd crush set" should validate, process, and ingest non-compiled versions of the crush map if a format is specified.

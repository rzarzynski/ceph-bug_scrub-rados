ceph-osd --mkfs --osd-uuid <uuid> -i 123 ...

--get-osd-fsid and --get-cluster-fsid

Go through the source and look at what the parser understands.

Documentation should prefer the term "uuid" everywhere, the "fsid" spelling is legacy.

The mailing list thread that prompted this (currently not up-to-date yet, and gmane is timing out):
http://thread.gmane.org/gmane.comp.file-systems.ceph.devel/8570
http://www.spinics.net/lists/ceph-devel/msg07979.html

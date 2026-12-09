Hello,
I created a ceph cluster using cephadm with ceph version reef 10 nodes, 3 mon nodes and 8 osd nodes. On top of that, I mount a cephfs and everything working well.

My problem is now, I tried to manage pg primaries using the pg_upmap_primary. This is where problems appeared. When i delete a file which has pgs subject to some pg_upmap_primary, the ceph filesystem created stucks, doing no other I/O operations.
I sincerely don't know what happen.
ceph health detail indicated "HEALTH_OK" during the whole process.
No crash are reported during the whole process, no error log either

I'm stuck on this for about 7 days and have no idea on how to fix this.

Thank you for reading me.

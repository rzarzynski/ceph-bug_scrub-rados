Running Ceph OSDs on commodity hardware often means that servers are not used exclusively for OSDs and may have other services running.
However active OSD will displace OS cache and negatively affect performance of other applications or daemons due to lack of (or inefficient use of) posix_fadvise/POSIX_FADV_DONTNEED to prevent caching of OSD's data.

On 0.78 I verified that hundreds of files (per OSD) in /var/lib/ceph/osd/ceph-* are completely or partially cached while OSD(s) are running.
I think it will be best to avoid any caching of OSD data due to low probability of cache hit.
Not caching OSD data will reduce cache pressure and will help to improve overall system performance by using cache more effectively.

Please implement posix_fadvise/POSIX_FADV_DONTNEED to prevent OSD data caching.

This may be related to #2733.

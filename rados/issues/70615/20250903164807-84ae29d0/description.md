Motivation is this email thread: https://lists.ceph.io/hyperkitty/list/ceph-users@ceph.io/thread/ZPWWSK7C6GJDMAVEI2DSCX66O2IZCKJU/#ZPWWSK7C6GJDMAVEI2DSCX66O2IZCKJU

Currently, if a user enables a mode in the balancer module that uses "pg-upmap-primary" (`upmap-read` or `read`), but then decides to switch back to a mode that does not use "pg-upmap-primary", no further read balancing occurs, but the mappings remain in the osdmap.

The balancer module should be enhanced to alert users about this and provide them an easy way to clear the mappings if they no longer want to use pg-upmap-primary. This is especially important when a user might want to use a client older than Reef their cluster, which will not be allowed if pg-upmap-primary mappings are still in use. Any attempt to set require_min_compat_client below Reef will result in the following error:
<pre>
Error EPERM: osdmap current utilizes features that require reef; cannot
set require_min_compat_client below that to luminous
</pre>

After the mappings are removed (currently allowed with "ceph osd rm-pg-upmap-primary-{all}"), the error will go away. But this may not be obvious to users who are new to the read balancer.

CRUSH represents weights using a 16.16 fixed-point format, where 0x10000 corresponds to a weight of 1.0. Bucket weights use the same representation, which means the maximum weight of a CRUSH bucket is capped to 65535.0:

<pre>
crush/crush.h:#define CRUSH_MAX_BUCKET_WEIGHT (65535u * 0x10000u)
</pre>

As a result, we currently only support clusters up to ~65.5 PiB.
Fix by making the device CRUSH weights equal to a scaling_factor times the device size, and add useful warnings so that admins reweight their OSDs well before hitting the 65536 TiB limit.

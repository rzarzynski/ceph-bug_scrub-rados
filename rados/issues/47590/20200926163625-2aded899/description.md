Since update to Nautilus (14.2.4 -> 14.2.10) scrub schedules stopped working, I used to have them in config file, but for some reasons newer version of ceph doesn't seem to process it (/etc/ceph/ceph.conf) and uses config that can be edited via dashboard.

I changed the values in dashboard to:

<pre><code class="text">
osd_scrub_begin_hour
Restrict scrubbing to this hour of the day or later
global: 1

osd_scrub_begin_week_day
Restrict scrubbing to this day of the week or later
osd: 0

osd_scrub_during_recovery
Allow scrubbing when PGs on the OSD are undergoing recovery
osd: false

osd_scrub_end_hour
Restrict scrubbing to hours of the day earlier than this
global: 6

osd_scrub_end_week_day
Restrict scrubbing to days of the week earlier than this
osd: 7
</code></pre>

but ceph still starts scrubbing every day at 22, is there any way to track down why is that?

Some examples from osd dump are below.  The full_ratio is .95, backfill_ratio .90 and nearfull_ratio .85.


<pre>
"full_ratio": 0.949999988079071,
"backfillfull_ratio": 0.8999999761581421,
"nearfull_ratio": 0.8500000238418579,
</pre>

Some fields from osd dump I'm not sure about.
<pre>
"weight": 0.904632568359375,
"primary_affinity": 0.451995849609375,
</pre>

Another example of useless precision:

<pre>
$ ceph daemon osd.0 compact
{
"elapsed_time": 0.087996230999999994
}


</pre>

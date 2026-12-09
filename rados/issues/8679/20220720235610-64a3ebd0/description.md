As discussed at some point, one of the annoyances is to have very cryptic logging messages (cryptic to those who have never seen anything like it
or are developers).

On the #ceph channel a day ago:

<pre>
<user> can anyone help me interpret this line: 7fede0763700  0 -- :/1040921 >> 172.16.17.55:6789/0 pipe(0x7feddc022470 sd=3 :0 s=1 pgs=0 cs=0 l=1 c=0x7feddc0226e0).fault
<other user> the machine youre on is unable to contact the monitor at 172.16.17.55
</pre>


If the machine is unable to contact the monitor, it would be really useful to have something that says that.

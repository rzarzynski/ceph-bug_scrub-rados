Dear maintainer,

The PG autoscaler is wrong when trying to calculate the RATE for a pool in Erasure Coding using technique=reed_sol_r6_op. It gives a rate of 0.0, and because of this the RATIO is 0, and the final NEW PG_NUM is the minimum.

<pre><code class="text">
ceph osd pool autoscale-status
POOL                     SIZE  TARGET SIZE               RATE  RAW CAPACITY   RATIO  TARGET RATIO  EFFECTIVE RATIO  BIAS  PG_NUM  NEW PG_NUM  AUTOSCALE  
MY_POOL                104.5T                             0.0         2348T  0.0000                                  1.0     512          32  off
</code></pre>

When trying to calculate the RATE, you're trying to get the "m" and the "k" of the reasure coding profile. But when using "technique=reed_sol_r6_op" the "m" isn't visible and is implied.

<pre><code class="text">
$ ceph osd erasure-code-profile get huitetdeux
crush-device-class=hdd
crush-failure-domain=host
crush-root=default
k=8
plugin=jerasure
technique=reed_sol_r6_op
w=8
</code></pre>

The "k" is clearly visible, but not the "m". I think the C code in "src/osd/OSDMap.cc" is facing this issue. In the Octopus Branch, in the function "OSDMap::pool_raw_used_rate" (line 6158) I think the code ecp.find("m") return ecp.end(), and the function return "0.0" because of this.

And, knowing RATE is 0, RATIO = SIZE * RATE / RAW = 0.

There is an extra step when using an Erasure Code Profile with "technique=reed_sol_r6_op", because it's now impossible to disable the autoscaler module. You need to to an extra "ceph osd pool set $YOUR_POOL pg_autoscale_mode off".

I think return of erasure code profile with technique=reed_sol_r6_op should be improved, or I should be able to disable the autoscaler module in Octopus like it was possible in nautilus.


Thanks

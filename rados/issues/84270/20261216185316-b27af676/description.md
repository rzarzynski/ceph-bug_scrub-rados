The output of "pg-upmap-primary" command is always redirected to error stream, irrespective of wether the command was executed successfully or not.

<pre>
ceph pg dump | grep ^79.0
79.0      129263                   0         0          0        0  132365312            0           0   7370         0      7370  active+clean  2023-09-21T11:20:19.097640+0000  5578'8262970   11132:9021938  [13,12,17]          13  [13,12,17]              13  5578'8262970  2023-09-21T11:20:19.097487+0000     5578'8262970  2023-09-20T12:17:52.153021+0000              0                   20  periodic scrub scheduled @ 2023-09-22T20:25:41.339770+0000                 129263                0
dumped all
</pre>

<pre>
[root@depressa003 ~]# ceph osd pg-upmap-primary 79.0 13 > stdout.log 2> stderr.log
[root@depressa003 ~]# cat stdout.log
[root@depressa003 ~]# cat stderr.log
Error EINVAL: osd.13 is already primary for pg 79.0
</pre>

<pre>
[root@depressa003 ~]# ceph osd pg-upmap-primary 79.0 12 > stdout.log 2> stderr.log
[root@depressa003 ~]# cat stdout.log
[root@depressa003 ~]# cat stderr.log
change primary for pg 79.0 to osd.12
</pre>

In the following command, the object exists in the pool, but there is no omap key "waldo". When the following is run:

<pre>
rados rmomapkey -p default.rgw.buckets.index .dir.81c100a9-fec5-40d3-9d74-31eccd432eb3.4137.1.0 waldo
echo $?
</pre>

No error message is produced on either stdout or stderr, and the exit status is 0.

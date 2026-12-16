Building the SnapMapper database in the OSD store should be possible as an offline COT operation.
The SnapMapper db contains two mappings:
<pre>
 *  1) hobject_t -> {snapid}
 *  2) snapid -> {hobject_t}
</pre>

This should be useful once, for some reason, the mappings are missing/corrupted.
For example, one possible reason for having corrupted keys would be stale Snapmapper keys in their pre-converted format.

See: https://github.com/ceph/ceph/pull/60855

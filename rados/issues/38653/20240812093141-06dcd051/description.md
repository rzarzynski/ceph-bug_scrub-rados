https://bugzilla.redhat.com/show_bug.cgi?id=1481306

<pre>When the pool has set quota and reach this value, the health goes HEALTH_WARN and "pool '<pool_name>' is full" is shown in output "ceph -s" and "ceph health detail", but does not specify what quota is reach or the value.</pre>

Essentially, we want to go from "pool 'testquotas' is full" to "pool 'testquotas' is full (reached quota's max_bytes: 1024M)" (or "max_objects: 512")

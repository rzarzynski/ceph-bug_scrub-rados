Instead of being derived from 'Error', the 'InvalidArgumentError' should be derived from 'OSError' which will handle the 'errno' argument.

<pre>
2018-06-26T18:37:49.507 INFO:tasks.workunit.client.0.smithi055.stderr:  File "<stdin>", line 4, in <module>
2018-06-26T18:37:49.507 INFO:tasks.workunit.client.0.smithi055.stderr:  File "rados.pyx", line 886, in rados.Rados.connect (/build/ceph-12.2.5-545-g1d08b91/obj-x86_64-linux-gnu/src/pybind/rados/pyrex/rados.c:10967)
2018-06-26T18:37:49.507 INFO:tasks.workunit.client.0.smithi055.stderr:  File "rados.pyx", line 465, in rados.make_ex (/build/ceph-12.2.5-545-g1d08b91/obj-x86_64-linux-gnu/src/pybind/rados/pyrex/rados.c:3339)
2018-06-26T18:37:49.508 INFO:tasks.workunit.client.0.smithi055.stderr:TypeError: InvalidArgumentError does not take keyword arguments
</pre>

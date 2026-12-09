<pre>
2021-02-26T22:50:05.890 DEBUG:teuthology.orchestra.run.smithi167:> sudo adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 120 ceph --cluster ceph pg dump --format=json
2021-02-26T22:50:06.083 INFO:teuthology.orchestra.run.smithi167.stdout:
2021-02-26T22:50:06.090 INFO:teuthology.orchestra.run.smithi167.stderr:Error EINVAL: unrecognized command
2021-02-26T22:50:06.092 DEBUG:teuthology.orchestra.run:got remote process result: 22
</pre>
/a/sage-2021-02-26_22:19:00-rados-wip-sage-testing-2021-02-26-1412-distro-basic-smithi/5916973

same symptom as #43582 but presumably a different root cause

cgroup allow cpuset to osd pod as blow:
<pre>
# cat /sys/fs/cgroup/cpuset/kubepods.slice/kubepods-besteffort.slice/kubepods-besteffort-poda3e235fd_f1a0_49cf_b372_43e95708d117.slice/cri-containerd-9e375c52aac64897c5225ab8fb1bda0568b87f55b43815f7bdf22e74fa1259bc.scope/cpuset.cpus
3,35-63,100-127
</pre>
but osd process really use cpuset as blow:
<pre>
# taskset -c -p 948575
pid 948575's current affinity list: 3
</pre>

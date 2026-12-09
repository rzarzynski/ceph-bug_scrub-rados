<pre>
125/175 Test   #4: smoke.sh ................................***Failed  245.97 sec
...
//home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1978: flush_pceph osd last-stat-seq 0
ERROR: ld.so: object 'ASAN_LIBRARY-NOTFOUND' from LD_PRELOAD cannot be preloaded: ignored.
ERROR: ld.so: object 'ASAN_LIBRARY-NOTFOUND' from LD_PRELOAD cannot be preloaded: ignored.
waiting osd.1 seq 38654705680
/home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1978: flush_pgtest 21474836500 -lt 21474836498
/home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1974: flush_pgfor s in '$seqs'
//home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1975: flush_pecho 1-38654705680
//home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1975: flush_pcut -d - -f 1
/home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1975: flush_pgosd=1
//home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1976: flush_pcut -d - -f 2
//home/jenkins-build/build/workspace/ceph-pull-requests/qa/standalone/ceph-helpers.sh:1976: flush_pecho 1-38654705680
/home/jenkins-build/build/workspace/ceph-pull-requests/qa/stErrors while running CTest
Build step 'Execute shell' marked build as failure
[PostBuildScript] - Executing post build scripts.
[ceph-pull-requests] $ /bin/sh -xe /tmp/jenkins8731416451300077444.sh
+ sudo reboot
</pre>

see https://jenkins.ceph.com/job/ceph-pull-requests/817/console

i tried to reproduce locally in my xenial docker container. but failed.

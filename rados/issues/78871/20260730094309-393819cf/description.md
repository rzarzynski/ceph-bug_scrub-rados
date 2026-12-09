/a/yuriw-2026-07-22_00:55:43-rados-wip-yuri8-testing-20260721.164157-umbrella-distro-default-trial/384054

rados/monthrash/{ceph clusters/9-mons mon_election/classic msgr-failures/few msgr/async objectstore/{bluestore/{alloc$/{bitmap} base mem$/{normal-1} onode-segment$/{512K-onoff} write$/{random/{compr$/{yes$/{zlib}} random}}}} rados supported-random-distro/{ubuntu_22.04} thrashers/sync-many workloads/rados_mon_workunits}

Test resulted in failure:

Command failed (workunit test mon/crush_ops.sh) on trial119 with status 139: 'mkdir -p -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=218cf0e7c554fc35561267ad69e276bf5755017c TESTDIR="/home/ubuntu/cephtest" CEPH_ARGS="--cluster ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 CEPH_MNT=/home/ubuntu/cephtest/mnt.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/workunits/mon/crush_ops.sh'

What appears to have happened is during the test, crush_ops.sh was executing crush commands. One of those commands (ceph osd crush rm rack-for-test) crashed resulting in a core dump.

Extracting the args from the core dump told us the program args were ceph osd crush rm rack-for-test, as mentioned above.

Branch that found this was a QA test branch (https://github.com/ceph/ceph-ci/commits/testing/wip-yuri8-testing-20260721.164157-umbrella), although none of the changes under test were client-side changes or changes that should have affected this.

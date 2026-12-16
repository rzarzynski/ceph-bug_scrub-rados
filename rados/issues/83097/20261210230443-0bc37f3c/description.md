_Analyzed by the qa_triage tool, with an AI analysis that a person checked before filing it._

Seen in 1 job of aainscow-2026-11-11_22:19:05-rados-wip-aainscow-stretch-poolmig-main-261111c-distro-default-gibba:
* https://pulpito.ceph.com/aainscow-2026-11-11_22:19:05-rados-wip-aainscow-stretch-poolmig-main-261111c-distro-default-gibba/749144/

Failure: Command failed (workunit test scrub/osd-scrub-repair.sh) on gibba023 with status 1: 'cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=41701f984b2e99b55ca683d34f15714426ac3b50 TESTDIR="/home/ubuntu/cephtest" CEPH_CLIENT_ID=0 CEPH_ARGS="--cluster=ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 CEPH_MNT=/home/ubuntu/cephtest/mnt.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh'

What the analysis found:

TEST_allow_repair_during_recovery ran `ceph-objectstore-tool --data-path td/osd-scrub-repair/0 SOMETHING remove` on a stopped OSD. The tool took SIGSEGV on thread 'log', in ceph::logging::Log::entry calling __pthread_mutex_unlock, and the helper's `return 1` failed the workunit. The `remove` code is not in the stack, so the stack does not show removal as the cause. A segfault alone is not a cause, and nothing here shows why the log thread's mutex was bad. Tracker #22201 is a different failure: a Jewel-era end_of_buffer abort in PG::read_info, with a different stack. Four tracker searches and two PR searches found nothing that fits. I could not read the diff of the PR under test that touches ceph_objectstore_tool.cc, because the under-test file truncates it. Its commit is about written_shards/shard_versions, and no frame points at it. The qa change to osd-scrub-repair.sh does not touch this call. So I blame neither. The result stays new, unmatched, for a person to file.

How to check it:
1. Find the failing command. Open teuthology.log and search for 'Command failed (workunit test scrub/osd-scrub-repair.sh)', then read the lines just before 'ERROR: Failure due to cores found'. The workunit failed with status 1. The test helper reports cores found, so a process dumped core.
   teuthology.log:98537: 2026-11-12T01:03:14.430 INFO:tasks.workunit.client.0.gibba023.stdout:ERROR: Failure due to cores found
2. Identify the crashed process. Search teuthology.log for 'core looks like'. The core is ceph-objectstore-tool's, run by the test on OSD 0's data path. No daemon crashed.
   teuthology.log:98667: 2026-11-12T01:03:19.777 INFO:teuthology.task.internal: core looks like: /tmp/tmpqzxu7xpk: ELF 64-bit LSB core file, x86-64, version 1 (SYSV), SVR4-style, from 'ceph-objectstore-tool --data-path td/osd-scrub-repair/0 SOMETHING remove', real uid: 1002, effective uid: 1002, real gid: 1002, effective gi...
3. Read the crash. Open teuthology.log at about line 98486 and read the next 10 lines. The tool took SIGSEGV on thread 'log'. The frames are only libc, __pthread_mutex_unlock and ceph::logging::Log::entry, with no object-removal code. The shell then reports 'core dumped' and the helper returns 1.
   teuthology.log:98487: 2026-11-12T01:03:14.211 INFO:tasks.workunit.client.0.gibba023.stderr:*** Caught signal (Segmentation fault) **
   teuthology.log:98488: 2026-11-12T01:03:14.211 INFO:tasks.workunit.client.0.gibba023.stderr: in thread 74f77f7ff6c0 thread_name:log
   teuthology.log:98492: 2026-11-12T01:03:14.212 INFO:tasks.workunit.client.0.gibba023.stderr: 3: (ceph::logging::Log::entry()+0x9f) [0x74f781531aef]
4. Compare with tracker #22201. Read tracker-22201.txt and compare its stack with the one above. #22201 is a Jewel-era end_of_buffer abort (SIGABRT) in PG::read_info / mark_pg_for_removal when removing a PG. That is a different signal, a different stack and a different operation, so this job does not belong in it. Searches for a segfault in Log::entry or pthread_mutex_unlock found no tracker issue or pull request.
   tracker-22201.txt:21: terminate called after throwing an instance of 'ceph::buffer::end_of_buffer'
5. What to do now. File a new RADOS tracker issue: ceph-objectstore-tool SIGSEGV on thread 'log' in Log::entry at pthread_mutex_unlock, seen in standalone osd-scrub-repair.sh. Attach the core and the stack above. Check whether the tool exits or destroys the Log while its thread still runs. Once the issue exists, add a record that hangs on this path (crash/client/unexplained) and checks the Log::entry frame together with ceph-objectstore-tool. Until then the job stays new for a person to decide.
   teuthology.log:98495: 2026-11-12T01:03:14.267 INFO:tasks.workunit.client.0.gibba023.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh: line 1459: 409204 Segmentation fault (core dumped) ceph-objectstore-tool --data-path $osd_data "$@"

What qa_triage's checks found:

<pre>
1. What went wrong first? crash: a process dumped core, and no daemon logged a crash: a client or a test program crashed
   teuthology.log:98658: 2026-11-12T01:03:16.876 WARNING:teuthology.task.internal:Found coredumps on ubuntu@gibba023.front.sepia.ceph.com, flagging run as failed
   teuthology.log:98576: teuthology.exceptions.CommandFailedError: Command failed (workunit test scrub/osd-scrub-repair.sh) on gibba023 with status 1: 'cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=41701f984b2e99b55ca683d34f15714426ac3b50 TESTDIR="/home/ubuntu/cephtest" CEPH_CLIENT_I
2. Which process crashed, and how? client: no daemon logged a crash, so it was a client or a test program: the core is ceph-objectstore-tool's
   teuthology.log:98667: 2026-11-12T01:03:19.777 INFO:teuthology.task.internal: core looks like: /tmp/tmpqzxu7xpk: ELF 64-bit LSB core file, x86-64, version 1 (SYSV), SVR4-style, from 'ceph-objectstore-tool --data-path td/osd-scrub-repair/0 SOMETHING remove', real uid: 1002, effective uid: 1002, real gid: 1002, effective gi
3. Which program crashed, and what did it say last? unexplained: ceph failed; the last error it printed says only that it failed: ERROR: Failure due to cores found
   teuthology.log:98537: 2026-11-12T01:03:14.430 INFO:tasks.workunit.client.0.gibba023.stdout:ERROR: Failure due to cores found
4. Why did the program fail? unknown: none of the failures this node knows
Inconclusive: crash/client/unexplained.
Facts: task=workunit; core=ceph-objectstore-tool; program=ceph; error=ERROR: Failure due to cores found
Question for a judge: Why did ceph fail?
</pre>

The lines that show it:

<pre>
teuthology.log:98658: 2026-11-12T01:03:16.876 WARNING:teuthology.task.internal:Found coredumps on ubuntu@gibba023.front.sepia.ceph.com, flagging run as failed
teuthology.log:98576: teuthology.exceptions.CommandFailedError: Command failed (workunit test scrub/osd-scrub-repair.sh) on gibba023 with status 1: 'cd -- /home/ubuntu/cephtest/mnt.0/client.0/tmp && CEPH_CLI_TEST_DUP_COMMAND=1 CEPH_REF=41701f984b2e99b55ca683d34f15714426ac3b50 TESTDIR="/home/ubuntu/cephtest" CEPH_CLIENT_ID=0 CEPH_ARGS="--cluster=ceph" CEPH_ID="0" PATH=$PATH:/usr/sbin CEPH_BASE=/home/ubuntu/cephtest/clone.client.0 CEPH_ROOT=/home/ubuntu/cephtest/clone.client.0 CEPH_MNT=/home/ubuntu/cephtest/mnt.0 adjust-ulimits ceph-coverage /home/ubuntu/cephtest/archive/coverage timeout 3h /home/ubuntu/cephtest/clone.client.0/qa/standalone/scrub/osd-scrub-repair.sh'
teuthology.log:98667: 2026-11-12T01:03:19.777 INFO:teuthology.task.internal: core looks like: /tmp/tmpqzxu7xpk: ELF 64-bit LSB core file, x86-64, version 1 (SYSV), SVR4-style, from 'ceph-objectstore-tool --data-path td/osd-scrub-repair/0 SOMETHING remove', real uid: 1002, effective uid: 1002, real gid: 1002, effective gid: 1002, execfn: '/usr/bin/ceph-objectstore-tool', platform: 'x86_64'
teuthology.log:98537: 2026-11-12T01:03:14.430 INFO:tasks.workunit.client.0.gibba023.stdout:ERROR: Failure due to cores found
</pre>

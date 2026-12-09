The following failure was seen on Squid:

/a/yuriw-2024-04-30_03:21:19-rados-wip-yuri4-testing-2024-04-29-0642-distro-default-smithi/7680137

LibRadosWatchNotifyECPP.WatchNotify of api_watch_notify_pp suite is started, but there's no indication that it
completed.

<pre>
2024-04-30T05:14:23.569 INFO:tasks.workunit.client.0.smithi163.stdout:      api_watch_notify_pp: Running main() from gmock_main.cc
2024-04-30T05:14:23.569 INFO:tasks.workunit.client.0.smithi163.stdout:      api_watch_notify_pp: [==========] Running 16 tests from 2 test suites.
2024-04-30T05:14:23.570 INFO:tasks.workunit.client.0.smithi163.stdout:      api_watch_notify_pp: [----------] Global test environment set-up.
2024-04-30T05:14:23.570 INFO:tasks.workunit.client.0.smithi163.stdout:      api_watch_notify_pp: [----------] 2 tests from LibRadosWatchNotifyECPP
2024-04-30T05:14:23.570 INFO:tasks.workunit.client.0.smithi163.stdout:      api_watch_notify_pp: [ RUN      ] LibRadosWatchNotifyECPP.WatchNotify
2024-04-30T05:14:23.570 INFO:tasks.workunit.client.0.smithi163.stderr:bash: line 1: 49193 Alarm clock             ceph_test_rados_api_watch_notify_pp --gtest_output=xml:/home/ubuntu/cephtest/archive/unit_test_xml_report/api_watch_notify_pp.xml 2>&1
2024-04-30T05:14:23.571 INFO:tasks.workunit.client.0.smithi163.stderr:     49194 Done                    | tee ceph_test_rados_api_watch_notify_pp.log
2024-04-30T05:14:23.571 INFO:tasks.workunit.client.0.smithi163.stderr:     49195 Done                    | sed "s/^/      api_watch_notify_pp: /"
</pre>

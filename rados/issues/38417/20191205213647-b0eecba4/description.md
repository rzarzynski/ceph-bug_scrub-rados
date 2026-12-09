<pre>
2019-02-20T23:44:10.316 INFO:tasks.workunit.client.0.smithi097.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2654: main:  test_mon_tell_help_command
2019-02-20T23:44:10.316 INFO:tasks.workunit.client.0.smithi097.stderr:/home/ubuntu/cephtest/clone.client.0/qa/workunits/cephtool/test.sh:2453: test_mon_tell_help_command:  ceph tell mon.a help
2019-02-20T23:44:20.428 INFO:tasks.workunit.client.0.smithi097.stderr:Traceback (most recent call last):
2019-02-20T23:44:20.429 INFO:tasks.workunit.client.0.smithi097.stderr:  File "/usr/bin/ceph", line 1242, in <module>
2019-02-20T23:44:20.430 INFO:tasks.workunit.client.0.smithi097.stderr:    retval = main()
2019-02-20T23:44:20.430 INFO:tasks.workunit.client.0.smithi097.stderr:  File "/usr/bin/ceph", line 1045, in main
2019-02-20T23:44:20.430 INFO:tasks.workunit.client.0.smithi097.stderr:    return do_extended_help(parser, childargs, target, None)
2019-02-20T23:44:20.430 INFO:tasks.workunit.client.0.smithi097.stderr:  File "/usr/bin/ceph", line 407, in do_extended_help
2019-02-20T23:44:20.430 INFO:tasks.workunit.client.0.smithi097.stderr:    return help_for_target(target, partial)
2019-02-20T23:44:20.430 INFO:tasks.workunit.client.0.smithi097.stderr:  File "/usr/bin/ceph", line 391, in help_for_target
2019-02-20T23:44:20.431 INFO:tasks.workunit.client.0.smithi097.stderr:    timeout=10)
2019-02-20T23:44:20.431 INFO:tasks.workunit.client.0.smithi097.stderr:  File "/usr/lib/python2.7/dist-packages/ceph_argparse.py", line 1463, in json_command
2019-02-20T23:44:20.431 INFO:tasks.workunit.client.0.smithi097.stderr:    raise RuntimeError('"{0}": exception {1}'.format(argdict, e))
2019-02-20T23:44:20.431 INFO:tasks.workunit.client.0.smithi097.stderr:RuntimeError: "None": exception "['{"prefix": "get_command_descriptions"}']": exception timed out
</pre>
/a/sage-2019-02-20_21:47:17-rados-wip-sage-testing-2019-02-20-0844-distro-basic-smithi/3619391

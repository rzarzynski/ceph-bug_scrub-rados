/a/lflores-2026-09-22_21:14:31-rados:standalone-main-distro-default-gibba/575671
<pre>
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr:////home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:99: get_asok_dir:  '[' -n '' ']'
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr:////home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:102: get_asok_dir:  echo /tmp/ceph-asok.39512
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:109: get_asok_path:  echo /tmp/ceph-asok.39512/ceph-mon.a.asok
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1225: get_config:  local daemon_asok=/tmp/ceph-asok.39512/ceph-mon.a.asok
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1226: get_config:  CEPH_ARGS=
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1226: get_config:  ceph --format json daemon /tmp/ceph-asok.39512/ceph-mon.a.asok config get fsid
2026-09-22T21:36:27.269 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1229: get_config:  jq -r .fsid
2026-09-22T21:36:27.346 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:478: run_mon:  get_config mon a mon_host
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1221: get_config:  local daemon=mon
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1222: get_config:  local id=a
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1223: get_config:  local config=mon_host
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1225: get_config:  get_asok_path mon.a
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:107: get_asok_path:  local name=mon.a
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:108: get_asok_path:  '[' -n mon.a ']'
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:////home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:109: get_asok_path:  get_asok_dir
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:////home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:99: get_asok_dir:  '[' -n '' ']'
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:////home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:102: get_asok_dir:  echo /tmp/ceph-asok.39512
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr:///home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:109: get_asok_path:  echo /tmp/ceph-asok.39512/ceph-mon.a.asok
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1225: get_config:  local daemon_asok=/tmp/ceph-asok.39512/ceph-mon.a.asok
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1226: get_config:  CEPH_ARGS=
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1226: get_config:  ceph --format json daemon /tmp/ceph-asok.39512/ceph-mon.a.asok config get mon_host
2026-09-22T21:36:27.347 INFO:tasks.workunit.client.0.gibba041.stderr://home/ubuntu/cephtest/clone.client.0/qa/standalone/ceph-helpers.sh:1229: get_config:  jq -r .mon_host
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:80: TEST_mon_client_connect:  port_forward 7132 7135
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:20: port_forward:  local source_port=7132
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:21: port_forward:  local target_port=7135
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:24: port_forward:  SOCAT_PIDS+=($!)
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:83: TEST_mon_client_connect:  ceph ping mon.a
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:23: port_forward:  socat TCP-LISTEN:7132,fork,reuseaddr TCP:localhost:7135
2026-09-22T21:36:27.496 INFO:tasks.workunit.client.0.gibba041.stderr:[errno 2] RADOS object not found (error calling ping_monitor)
2026-09-22T21:36:27.498 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:83: TEST_mon_client_connect:  return 1
</pre>

Looks like a possible race condition where the test forwards the mon to a new port, but then immediately tries to reconnect before the forwarding has finished:
<pre>
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:80: TEST_mon_client_connect:  port_forward 7132 7135
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:20: port_forward:  local source_port=7132
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:21: port_forward:  local target_port=7135
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:24: port_forward:  SOCAT_PIDS+=($!)
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:83: TEST_mon_client_connect:  ceph ping mon.a
2026-09-22T21:36:27.426 INFO:tasks.workunit.client.0.gibba041.stderr:/home/ubuntu/cephtest/clone.client.0/qa/standalone/mon/mon-bind.sh:23: port_forward:  socat TCP-LISTEN:7132,fork,reuseaddr TCP:localhost:7135
2026-09-22T21:36:27.496 INFO:tasks.workunit.client.0.gibba041.stderr:[errno 2] RADOS object not found (error calling ping_monitor)
</pre>

All of the above operations happen within the same millisecond.

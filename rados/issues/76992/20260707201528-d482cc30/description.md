/a/jayaprakash-2026-05-27_10:33:30-rados-wip-jaya-bs-testing-26-05-2026-distro-default-trial
5 jobs: ['241059', '240904', '240972', '241041', '240900']

<pre>
description: rados/upgrade/parallel/{0-random-distro$/{centos_9.stream} 0-start 1-tasks
  mon_election/connectivity overrides/{upgrade_ignorelist_health} upgrade-sequence
  workload/{ec-rados-default rados_api rados_loadgenbig rbd_import_export test_rbd_api
  test_rbd_python}}
duration: 7094.461105108261
failure_reason: '"2026-05-27T13:10:00.000125+0000 mon.a (mon.0) 652 : cluster [WRN]     all
  OSDs are running umbrella or later but require_osd_release < umbrella" in cluster
  log'
</pre>

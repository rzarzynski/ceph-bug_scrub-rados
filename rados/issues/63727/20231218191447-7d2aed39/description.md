When using log_to_syslog to dump logs to remote,
Before printing a ceph log, a "log to syslog" will be printed.
This makes absolutely no sense.

So we adjusted the default log level to 30

https://github.com/ceph/ceph/pull/52145

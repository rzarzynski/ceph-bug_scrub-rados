With osd_pool_default_pg_autoscale_mode="on"

../qa/run-standalone.sh TEST_rep_recovery_unfound

The test failure doesn't matter, but this PG state seen at the end of the test may be a problem.  At least with recovery it is halted as indicated with recovery_unfound PG state.

2.1           0                  0        0         0       0      0           0          0   0        0                          unknown 2019-09-19T18:52:36.610738-0700     0'0      0:0      []         -1      []             -1        0'0 2019-09-19T18:52:36.610738-0700             0'0 2019-09-19T18:52:36.610738-0700             0
2.3           0                  0        0         0       0      0           0          0   0        0                          unknown 2019-09-19T18:52:36.610738-0700     0'0      0:0      []         -1      []             -1        0'0 2019-09-19T18:52:36.610738-0700             0'0 2019-09-19T18:52:36.610738-0700             0

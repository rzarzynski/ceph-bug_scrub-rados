We have two separate clusters running reef (18.2.1) and both of them are have PGs stuck during a scrub (not a deep-scrub from what I can tell).

The first one on cluster1 is for a PG in the default.rgw.buckets.index pool:
<pre>
# ceph pg 6.446 query | jq .scrubber
{
  "active": true,
  "epoch_start": "11242",
  "start": "6:62200000::::0",
  "end": "6:62200000::::0",
  "max_end": "6:62234a02:::.dir.REDACTED:0",
  "subset_last_update": "63890'1320751",
  "deep": false,
  "req_scrub": false,
  "auto_repair": false,
  "check_repair": false,
  "deep_scrub_on_error": false,
  "priority": 5,
  "shallow_errors": 0,
  "deep_errors": 0,
  "fixed": 0,
  "waiting_on_whom": [
    "249"
  ],
  "schedule": "scrubbing"
}
# ceph pg ls scrubbing | grep "^6\.446"
6.446      1160         0          0        0             0    188968890      528342  1445      3000       active+clean+scrubbing        11w  98271'1860483  98271:508949602                              [225,418,182,318,249]p225                              [225,418,182,318,249]p225  2025-01-22T14:54:43.651651-0500  2025-01-20T01:11:44.025738-0500                    1  scrubbing for 7038536s
</pre>

The second one on cluster2 is for a PG in the default.rgw.buckets.data pool:
<pre>
# ceph pg 8.1fd5 query | jq .scrubber
{
  "active": true,
  "epoch_start": "10907",
  "start": "8:abf80000::::0",
  "end": "8:abf80000::::0",
  "max_end": "8:abf800bc:::REDACTED:0",
  "subset_last_update": "0'0",
  "deep": false,
  "req_scrub": false,
  "auto_repair": false,
  "check_repair": false,
  "deep_scrub_on_error": false,
  "priority": 5,
  "shallow_errors": 0,
  "deep_errors": 0,
  "fixed": 0,
  "waiting_on_whom": [
    "462(4)"
  ],
  "schedule": "scrubbing"
}
# ceph pg ls scrubbing | grep "^8\.1fd5"
8.1fd5   414985         0          0        0  289578966692            0           0  1380      3000       active+clean+scrubbing     3M   93896'734780   93896:3966495    [405,178,367,24,462,355,308,326,66,250,123,499]p405    [405,178,367,24,462,355,308,326,66,250,123,499]p405  2025-01-03T01:09:41.958527-0500  2024-12-29T03:27:53.091231-0500                  101  scrubbing for 8736357s
</pre>

The logs have long since rolled off, but is there anything I can grab now before doing a 'ceph pg repeer' on those PGs?

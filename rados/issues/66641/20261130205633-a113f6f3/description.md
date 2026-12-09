Over the years, we've observed many Ceph users in critical situations involving data loss due to initial poor designs or incorrect configurations.
In several cases where data loss occurred, it was attributed to the use of min_size=1 (with replicated pools) or min_size < k+1 (with erasure-coded pools).

In this conversation [1], Wes suggested that Ceph itself could display a HEALTH_WARN message (in "ceph -s", "ceph health detail", etc.) - that could be muted - when using replicated pools with min_size=1 are used, or using erasure-coded pools with min_size < k+1. This would alert users about the increased risk of data loss/incomplete PGs/Unfound objects when using these values and discourage their use.

This tracker is to discuss the feasibility of implementing such warning.

[1] https://www.mail-archive.com/ceph-users@ceph.io/msg25622.html

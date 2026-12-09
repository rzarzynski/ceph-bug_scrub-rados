We are able to create MSR EC profile and pools based on the profile, even when the provided inputs are invalid and cannot be satisfied.

For eg, In a 4 node cluster, where failure domain is host, we should be able to create MSR profiles, where, at max, we can have "crush-num-failure-domains" value to 4. 

Basically the value of "crush-num-failure-domains" should always less or equal to no. of buckets present for the failure domain, in this case host, where the host count is 4. 

Currently, we can create profiles and pools, where "crush-num-failure-domains" can exceed the number of failure domains available. when pools with such profiles are created, the pool just stays in undersized state. 

We need to restrict profile creations to values that are valid, and fail the creation of profile when len(crush num failure domain) > no of buckets of that kind.

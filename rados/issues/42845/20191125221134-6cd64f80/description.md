https://nvd.nist.gov/vuln/detail/CVE-2019-14818 affects many versions of `dpdk`.

In ceph, you appear to bundle versions of `dpdk` through the bundling of `spdk`. As such, it is your responsibility to assess whether this issue is applicable to you and update it to a safe version if necessary, including making any required backports/stable releases for affected branches.

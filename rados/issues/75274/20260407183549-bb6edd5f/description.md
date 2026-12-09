Currently, running OSDs within rook I have found that `ceph device get-health-metrics` doesn't work.
This is because smartctl is called unconditionally with `sudo` and `sudo` is not setup to run within the container: https://github.com/ceph/ceph/blob/d5e63bc7d1e32c58f308d7135da7063a076b3159/src/common/blkdev.cc#L617

<pre>
sudo -n /usr/sbin/smartctl -x --json=o /dev/nvme0n1
sudo: PAM account management error: Authentication service cannot retrieve authentication info
sudo: a password is required
</pre>

I have proposed a fix by modifying the container environment to allow sudo: https://github.com/ceph/ceph/pull/67409
I was given pushback to this approach of modifying the container environment.

The alternative of modifying the container is to introduce a new OSD configuration value which disables using `sudo` when calling `smartctl`.
A configuration option called something like `osd_use_sudo` could be created, and then in containerized environments (such as Rook) we could enable that configuration option to not run sudo within OSD containers.

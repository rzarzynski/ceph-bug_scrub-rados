See https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=8d19f1c8e1937baf74e1962aae9f90fa3aeab463

The ceph-osd and ceph-mon daemons should set the PR_SET_IO_FLUSHER process option so that syscalls don't cause recursive IO operations back on itself in hyper-converged scenarios.

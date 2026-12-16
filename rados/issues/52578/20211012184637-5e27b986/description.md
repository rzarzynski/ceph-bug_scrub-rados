CLI - osd pool rm --help message is wrong or misleading

Version-Release number of selected component (if applicable):
16.2.0-117.el8cp

How reproducible:
Always

Steps to Reproduce:
1. configure a cluster and create a pool
2. try to delete pools using help message 

Actual results:
# ceph osd pool rm --help | grep "osd pool rm"
osd pool rm <pool> [<pool2>] [--yes-i-really-really-mean-it] [--yes-i-really-really-mean-it-not-faking]   remove pool

# ceph osd pool rm i_pool_er_1 i_pool_rep --yes-i-really-really-mean-it --yes-i-really-really-mean-it-not-faking
Error EPERM: WARNING: this will *PERMANENTLY DESTROY* all data stored in pool i_pool_er_1.  If you are *ABSOLUTELY CERTAIN* that is what you want, pass the pool name *twice*, followed by --yes-i-really-really-mean-it.


Expected results:
Provide apt information

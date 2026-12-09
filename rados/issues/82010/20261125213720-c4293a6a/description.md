This is a request to print a warning if any user tries to modify the permissions for client.admin keyring and if they still want to do it, they should pass --yes-i-really-mean-it to double confirm and take a conscious decision. 

Usecase: client.admin keyring was modified unintentionally to exclude mgr permissions, causing all mgr commands to fail including 'ceph auth' commands to revert the changes.

Steps to Reproduce:
1. Deploy a Ceph cluster
2. Execute - ceph fs authorize cephfs01 client.admin / rw 
3. All mgr commands fail ( step #2 updates client.admin keyring to exclude 'mgr caps' )

ceph auth get client.admin 

ceph orch host ls

ceph auth caps client.admin mon 'allow *' osd 'allow *' mgr 'allow *' mds 'allow *'

Actual results:

Users can modify client.admin keyring without warning message or confirmation. 

Expected results:
Warning message to be printed when user tries to modify client.admin keyring.
Pass --yes-i-really-mean-it to double confirm changes.

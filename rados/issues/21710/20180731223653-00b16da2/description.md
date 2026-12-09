implement * wildcard to allow access to namespaces starting with a given string

allow rw namespace=cephfs_a*

would allow access to cephfs_a, cephfs_a_vol1, etc.

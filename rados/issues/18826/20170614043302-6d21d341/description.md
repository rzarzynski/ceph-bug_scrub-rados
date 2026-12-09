Allow using an external DB file for extended attributes (xattr) like Samba does[1], this would bring ceph on OSes which do not support xattr.

[1] https://www.samba.org/samba/docs/man/manpages/vfs_xattr_tdb.8.html

I'd be happy to test diffs for this feature on OpenBSD.

less IO when using a plain file as the store for testing bluestore if posix_fallocate() is not available.


see https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=sysdeps/posix/posix_fallocate64.c

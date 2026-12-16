because cephfs file snapcontext seq may start from 1, we find that in a never snaped fs,
the flush of file will delete the head with snapcontext 0, and send copy_from with snapcontext 1,
although the copy_from will remove base object, but the key point is deletion and copy_from is not atomic.

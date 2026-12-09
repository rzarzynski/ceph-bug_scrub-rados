After the fix for 2209 we still need to periodically create a transaction to persist the read stats.  This can be skipped if other operations happen to have done it for us.

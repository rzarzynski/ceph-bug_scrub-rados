roll back an entire pool to a previous snapshot.  this is O(n): we enumerate objects and call rollback() on each one.

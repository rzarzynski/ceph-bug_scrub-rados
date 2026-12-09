This could block the fast dispatch path, since fast dispatch takes pg_map_lock for read, so this makes it possibly block on the pg_lock.

Check for other instances of pg_map_lock being taken for write as well.

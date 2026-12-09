It would be nice if the monitor had explicit mappings from OSDs->pools and back again. You can work this out by iterating through the PG map if necessary, but that's error prone and doesn't scale well for doing dynamic queries.

The immediate use case is quickly determining how many OSDs would be involved in increasing the pg_num of a pool (#6922), but I think having it easily available would quickly result in other use cases like monitoring.

This is unlikely in practice, but it's casting the age in msec from uint64_t to int in the return. It should probably cap the returned age at INT_MAX.

The "scrub workflow":https://github.com/ceph/ceph/blob/firefly/src/osd/PG.cc#L3856 collects information and use them. It starts when the PG enters scrubbing and ends with it. It would be convenient to generalize the workflow so that it can be called from all parts of the code that could contribute to it. 

For instance ( that's what happened in #8914 ), when *get_omap_iterator* returns an empty pointer because the underlying file no longer exists in the FileStore, it should skip it and telle scrubbing about this inconsistency.

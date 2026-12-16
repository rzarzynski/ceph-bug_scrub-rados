Just looking at source organization, I see snap_set_diff.cc in librados, but it's only
linked into librbd; perhaps it should be in librados instead (and exposed there)

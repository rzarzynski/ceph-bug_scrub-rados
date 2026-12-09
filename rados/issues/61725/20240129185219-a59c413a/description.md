When deploy osd in multi-sites cluster, journal shows 'preload extblkdev plugins' (screenshot in attachment)

And after analysis, I found the reason is that 'libcap' versions are different in every node. And 'extblkdev' module is added in https://github.com/ceph/ceph/pull/46037, actually it lacks of a thing like 'version requirement' in spec. Not sure which version should be assigned.

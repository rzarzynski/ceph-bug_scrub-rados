@CrushWrapper::device_class_clone()@ gives a shadow (device class) bucket as many weight set positions as its bucket has. When the bucket is straw2 but has no weight set, in a map that has one, the shadow gets 0 positions and a @weight_set@ from @calloc(0, ...)@, which glibc returns as a pointer that is not NULL. @get_choose_arg_weights()@ in @src/crush/mapper.c@ uses any weight set that is not NULL and clamps the position to @weight_set_positions - 1@, which is -1, so it reads @weight_set[-1]@, from before the allocation.

A straw2 bucket with OSDs and no weight set arises when a straw bucket is converted with @ceph osd crush set-all-straw-buckets-to-straw2@ after a weight set was created. Weight sets cover only straw2 buckets, and the conversion changes only the bucket's algorithm. Any later CRUSH change that adjusts a weight fills in a weight set for every bucket that lacks one, which closes the gap.

Encoding skips weight set entries with no positions, so maps that daemons decode are not affected. A process that rebuilds the shadow trees and then maps in the same process is affected. Reading the code, @crushtool --rebuild-class-roots --test@ is one. In a unit test with a straw root, a compat weight set, the conversion and a replicated rule on class @hdd@, mapping crashed with a segmentation fault.

The code is the same on main.

Found while working on https://tracker.ceph.com/issues/82900.

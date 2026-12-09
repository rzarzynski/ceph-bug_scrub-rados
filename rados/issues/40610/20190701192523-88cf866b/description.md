For a scenario where for some reason snapset information gets corrupt and there is a clone in the objectstore, reconnect it to the head object by adding that clone into the snapset information.

I have to think about whether it is even possible to generate reasonable clone_overlap and clone_snaps information after it has been lost.

What about snapmapper?

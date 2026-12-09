cluster on mira045 et. al. had bad disk on osd.25; marked out, much data extracted, but for some
reason one pgid (2.1b7) wouldn't recover.  osd.25 taken down; mark_unfound_lost revert tried to repair;
fails with 

Error EINVAL: pg has 32 objects but we haven't probed all sources, not marking lost

apparently because the OSDmap still thinks osd.25 is a possible source, even though it's no longer
in crush and in fact has been "osd rm"ed.

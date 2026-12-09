Since 3cde1421504 ("osd/scrub: fix initiation path of operator-commanded
scrubs"), scrub_requested() returns early for a PG that is not yet
registered for scrubbing (not clean). A "ceph pg scrub/deep-scrub/repair"
issued while the PG is recovering or backfilling reports success, but the
request is lost and no scrub runs once the PG becomes clean.

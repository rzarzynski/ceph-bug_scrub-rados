Request to add new PG states to provide feedback to the admin when a PG scrub/repair is scheduled ( via command line, or a triggered deep-scrub after inconsistency identified in scrub ).  At this time, it's difficult (impossible without looking at debug logs) to tell when and which PG scrub/repair is scheduled which can lead to admin confusion if their issued command is being honored by the cluster.

Possible new states:
  deepscrub_wait
  scrub_wait
  repair_wait

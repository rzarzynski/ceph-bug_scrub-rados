The log shows:
@
osd-recovery-scrub.sh:182: TEST_recovery_scrub_2:  echo 'Recovery never started'
@

Even though recovery has started. Reason: the test polls the 'pg stat' for the string 'recovering', but misses the short period when
that state is displayed.

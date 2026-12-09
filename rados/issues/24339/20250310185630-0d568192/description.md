FULL_FORCE ops are dropped if fail-safe full check fails in do_op().  scan_requests() uses op->respects_full() which returns false for FULL_FORCE ops.  This means that stuck FULL_FORCE ops may not get resent.

FULL_TRY ops aren't resent for the same reason, but they are never dropped -- either -ENOSPC or -EDQUOT is returned to the client.

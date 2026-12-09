After recent snap trimming changes, upgrade tests have been failing on slow machines (VPS) with "AssertionError: failed to complete snap trimming before timeout"

Suggested fix is to extend the FATAL_TIMEOUT value.

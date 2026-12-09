Recovery/backfill testing was performed with OSDs on SSDs and with Erasure Coded backend. Tests with 'high_client_ops' mClock profile consistently showed higher client latency (avg & percentile) when compared to WPQ and other mClock profiles. The expectation is that with 'high_client_ops' profile, the client latency (avg and percentile) should be the lowest.

This bug is to track & investigate why the measured client latency with 'high_client_ops' profile is the highest.

The client latency comparison graph and the backfill rates graph across WPQ and mClock profiles are attached.

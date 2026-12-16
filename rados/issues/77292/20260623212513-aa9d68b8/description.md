Issue: When a transaction truncates an object and then writes to it, the read mask calculation was not being constrained to the truncate range. This caused unnecessary reads of data beyond the truncate point that would be discarded anyway.

Fix: Intersect the to_read mask with the truncate range in ECTransaction::WritePlanObj constructor, ensuring we only read data that will actually be preserved after the truncate.

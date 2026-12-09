A client at epoch e should not have to wait for an osd to catch up to epoch e unless the mapping changed in epoch e.  Generally a message should be tagged with the earliest valid epoch.

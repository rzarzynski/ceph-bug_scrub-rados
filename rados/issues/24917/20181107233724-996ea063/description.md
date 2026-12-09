Once the data_digest is no longer being used, but is still set from an earlier version, we can get EIO from read but deep-scrub doesn't report errors.

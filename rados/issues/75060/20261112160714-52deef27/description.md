Currently, many services, such as RBD, RGW and CephFS, require a Replicated pool for metadata, even when the data pool is Erasure Coded.

With the new support for omap operations and Cls method calls in EC, these services should be able to work with EC metadata pools.

This will require code changes to enable this functionality, and Teuthology testing to ensure that this all works as expected.

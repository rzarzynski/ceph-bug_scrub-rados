<pre>
Found testing https://github.com/ceph/ceph/pull/69112 (pool migration, not yet merged), by reading
the code; not yet seen in a test.

When a migration starts, the monitor sets pg_autoscale_mode off and FLAG_NOPGCHANGE on the source and
the target, without keeping the old values. When it finishes, it sets the target's autoscale mode to
on and clears nopgchange (unless osd_pool_default_flag_nopgchange is set), whatever the pool had or
the migrate asked for. A pool migrated with --autoscale_mode off, or copied from a pool with autoscale
off or warn or with nopgchange set, ends with autoscale on and nopgchange clear.
</pre>

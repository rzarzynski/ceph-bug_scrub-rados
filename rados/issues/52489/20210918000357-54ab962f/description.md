I'm in the midst of an upgrade from Octopus to Pacific. Due to issues during the upgrade, rather than simply upgrading the existing mons I decided to add a new Octopus mon to the existing quorum of 3, and test upgrading the new mon. The upgrade went fine, but a short time after the new octopus mon came up, the health of the cluster was alarming, with _ALL_ pgs showing as inactive / unknown:

<pre>
$ ceph -s
  cluster:
    id:     c6618970-0ce0-4cb2-bc9a-dd5f29b62e24
    health: HEALTH_WARN
            Reduced data availability: 5721 pgs inactive
            (muted: OSDMAP_FLAGS POOL_NO_REDUNDANCY)

  services:
    mon: 4 daemons, quorum k2,b2,b4,b5 (age 43m)
    mgr: b5(active, starting, since 40m), standbys: b4, b2
    osd: 78 osds: 78 up (since 4d), 78 in (since 3w)
         flags noout

  data:
    pools:   12 pools, 5721 pgs
    objects: 0 objects, 0 B
    usage:   0 B used, 0 B / 0 B avail
    pgs:     100.000% pgs unknown
             5721 unknown

$ ceph health detail
HEALTH_WARN Reduced data availability: 5721 pgs inactive; (muted: OSDMAP_FLAGS POOL_NO_REDUNDANCY)
(MUTED) [WRN] OSDMAP_FLAGS: noout flag(s) set
[WRN] PG_AVAILABILITY: Reduced data availability: 5721 pgs inactive
    pg 6.fcd is stuck inactive for 41m, current state unknown, last acting []
    pg 6.fce is stuck inactive for 41m, current state unknown, last acting []
    pg 6.fcf is stuck inactive for 41m, current state unknown, last acting []
    pg 6.fd0 is stuck inactive for 41m, current state unknown, last acting []
    ...etc.
</pre>

Removing the Pacific mon restored the status to HEALTH_OK.

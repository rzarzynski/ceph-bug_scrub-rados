Hi,

a deep scrub revealed 59 active+clean+inconsistent PGs at one customer's cluster and 50 active+clean+inconsistent PGs at another customer's cluster.

This was after upgrading to 12.2.7.

The PGs belong to pools that hold qemu+rbd images.

"ceph pd repair" does not work as data_digests seem not to match:

2018-07-19 09:47:49.945406 osd.4 [ERR] 3.1 shard 2: soid 3:804f3088:::rb.0.7dccf5.238e1f29.000000003254:head data_digest 0x39c70649 != data_digest 0xe1be12c4 from auth oi 3:804f3088:::rb.0.7dccf5.238e1f29.000000003254:head(21955'1832257 client.152883867.0:435732 dirty|data_digest|omap_digest s 4194304 uv 1832257 dd e1be12c4 od ffffffff alloc_hint [4194304 4194304 0])

We started to "out" one OSD and are waiting for the backfilling now (as suggested in https://access.redhat.com/solutions/1460213), but this is a very time consuming procedure.

What can we do?

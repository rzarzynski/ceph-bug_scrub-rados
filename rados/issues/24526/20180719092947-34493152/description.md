After some amount of test actions involving creating pools with size=min_size=1 and then deleting them, most OSDs fail to start with the following message:

    -1> 2018-06-14 18:21:50.273 7f00cc19b1c0 -1 osd.0 2402 init missing pg_pool_t for deleted pool 16 for pg 16.42; please downgrade to luminous and allow pg deletion to complete before upgrading

That wasn't an upgrade from Luminous so I think it's a bug: Mimic should not generate database states leading to creation of legacy pgs.

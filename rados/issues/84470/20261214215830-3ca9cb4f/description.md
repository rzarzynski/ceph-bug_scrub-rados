On 20.2.4 with the legacy EC backend (allow_ec_optimizations off), backfill of one PG stopped on a single object for 6 days. Repeering and restarting the primary didn't help. There was no recovery error, no unfound object and no slow op warning; the PG just sat in backfilling with rops=3.

The pool is jerasure reed_sol_van k=15 m=5, size 20, min_size 16. In this PG, shard 1 had no acting OSD and was backfilling to osd.2104. Shard 15 was on osd.795, which was out and draining, and was also backfilling to osd.760 (which already had the object). Shards 16-19 were acting and complete. osd.795's disk returns EIO for its shard of the stuck object.

With debug_osd 20 on the primary, the recovery op reads shards 0 and 2-15, osd.795 returns -5, and the retry sends nothing:

handle_sub_read_reply shard=795(15) error=-5
handle_sub_read_reply minimum_to_decode failed
send_all_remaining_reads have/error shards=0,2,3,4,5,6,7,8,9,10,11,12,13,14,15
get_all_avail_shards: checking acting ... 807(18) 859(19) ... 1775(17) 1942(16)
get_all_avail_shards: checking backfill 760(15)
get_all_avail_shards: checking backfill 2104(1)
do_read_op: starting read ReadOp(tid=630, to_read={<obj>=read_request_t(to_read=[0,4177920,0], need={}, ...)}, complete={<obj>=read_result_t(r=0, errors={795(15)=-5}, ...

No sub-read follows, nothing completes or fails the read, and the recovery op waits forever.

I think the cause is in ECCommonL.cc. send_all_remaining_reads() builds already_read from shard ids, so it has 0 and 2-15, including 15 even though that read failed. get_remaining_shards() then skips 795(15) as an error shard but adds shard 15 back from the backfill target 760(15), so jerasure picks 0 and 2-15 again. Every one of those is in already_read, so shards_left is empty and the function returns 0 instead of -EIO. Shards 16-19 never get asked.

Stopping osd.795 worked around it. The next read left out the failing OSD and backfill moved past the object within 30 seconds.

Could get_remaining_shards() either compare by pg_shard_t instead of shard id, so a shard that failed on one OSD can still be read from another, or leave out shards it has already tried before calling minimum_to_decode? Either way, an empty shards_left after an error should probably return -EIO so the read fails instead of hanging.

The same code is in v20.2.5 and main. I have the primary's debug log for the window if it helps.

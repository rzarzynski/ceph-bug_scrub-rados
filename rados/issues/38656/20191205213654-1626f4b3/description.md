/a/sage-2019-03-10_18:54:11-rados-wip-sage2-testing-2019-03-10-1053-distro-basic-smithi/3705804

pg 1.0 scrub does not complete, and is continually rejected from osd.3:
<pre>
2019-03-10 19:29:49.712 7f951bd2f700 10 osd.3 46 dequeue_op 0xdea6dc0 prio 127 cost 0 latency 0.000104 MOSDScrubReserve(1.2 REQUEST e46) v1 pg pg[1.2( empty local-lis/les=43/45 n=0 ec=34/34 lis/c 43/43 les/c/f 45/45/0 43/43/34) [0,7,1,3] r=3 lpr=43 crt=0'0 active mbc={}]
2019-03-10 19:29:49.712 7f951bd2f700 20 osd.3 46 share_map osd.0 v2:127.0.0.1:6804/12582 46
2019-03-10 19:29:49.712 7f951bd2f700 20 osd.3 46 should_share_map osd.0 v2:127.0.0.1:6804/12582 46
2019-03-10 19:29:49.712 7f951bd2f700 10 osd.3 pg_epoch: 46 pg[1.2( empty local-lis/les=43/45 n=0 ec=34/34 lis/c 43/43 les/c/f 45/45/0 43/43/34) [0,7,1,3] r=3 lpr=43 crt=0'0 active mbc={}] _handle_message: 0xdea6dc0
2019-03-10 19:29:49.712 7f951bd2f700  7 osd.3 pg_epoch: 46 pg[1.2( empty local-lis/les=43/45 n=0 ec=34/34 lis/c 43/43 les/c/f 45/45/0 43/43/34) [0,7,1,3] r=3 lpr=43 crt=0'0 active mbc={}] handle_scrub_reserve_request MOSDScrubReserve(1.2 REQUEST e46) v1
2019-03-10 19:29:49.712 7f951bd2f700 20 osd.3 pg_epoch: 46 pg[1.2( empty local-lis/les=43/45 n=0 ec=34/34 lis/c 43/43 les/c/f 45/45/0 43/43/34) [0,7,1,3] r=3 lpr=43 crt=0'0 active mbc={}] handle_scrub_reserve_request: failed to reserve remotely
</pre>

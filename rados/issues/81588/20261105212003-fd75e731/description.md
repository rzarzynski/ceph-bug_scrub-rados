Summary

A ceph-mon was running on a host that is listed in mon_host and has a [mon.c] section in ceph.conf, but that is NOT a member of the monmap. It held the cluster's valid mon. keyring, so both quorum mons authenticated it, and it exchanged ~19,000 messages per second with each of them indefinitely. Both quorum mons grew without bound in the buffer_anon mempool, at roughly 35-39 MB/s (~130 GiB/hour), until the kernel OOM-killed them (observed at ~243 GiB RSS). With a 2-mon monmap, this repeatedly took the whole cluster offline. Stopping the stray daemon stopped the growth immediately.

The stray mon came from a misconfiguration. Even so, a single unranked peer should not be able to cause unbounded memory growth on the quorum mons which took down the cluster every hour and a half. 

Environment

* Ceph 19.2.2 (19.2.2-pve1~bpo12+1), Proxmox VE 8, Debian 12, kernel 6.8.12-14-pve
* monmap e2: 2 mons, mon.a (leader) and mon.b (peon). 8 OSDs on 2 hosts. RBD only.
* Host C is listed in mon_host and has a [mon.c] section, but mon.c is not in the monmap. ceph-mon@c was enabled and running with the cluster's mon. key. How it got into this state is unconfirmed: either an incomplete mon create, or the monmap was rebuilt without it.

Observations

Perf-counter deltas over 30 s, taken on both quorum mons ~3 minutes after restarting them:

<pre>
                                       mon.a (leader)   mon.b (peon)
AsyncMessenger::Worker-1 recv msgs       19,177/s         19,096/s
AsyncMessenger::Worker-1 send msgs       19,177/s         19,094/s
msgr recv bytes                           4.0 MB/s         4.0 MB/s
msgr send bytes                           6.1 MB/s         5.2 MB/s
mempool buffer_anon_bytes                +34.9 MB/s       +38.7 MB/s
mempool buffer_anon_items                 +8.7k/s          +9.7k/s
paxos commit                              0.9/s            0.9/s
throttle-msgr_dispatch_throttler-mon val  0                0
mon num_sessions                          9                17
mon session_add / session_rm              0.1 / 0.6 /s     0.2 / 1.0 /s
</pre>

For comparison, a healthy 3-mon lab cluster shows ~10 msgs/s, and buffer_anon stays flat at ~0.7 MB.

* buffer_anon in the 3 minutes after restart: mon.a 0.05 -> 6.46 GiB, mon.b 0.12 -> 7.03 GiB.
* In an earlier run, after ~60 minutes: mon.a 147.0 GB in 36.7M items, mon.b 151.6 GB in 37.8M items (~4 KiB per item). All other mempools were KB-sized (osdmap ~6 KB, pgmap ~6 KB). The on-disk stores were 18 MB and 57 MB.
* heap stats: 172.6 GiB and 176.5 GiB "in use by application", with freelists under 0.4 GiB. So this is real allocation, not tcmalloc retaining freed memory.
* ss: the only mon sockets with a non-zero Send-Q were the ones from host C: 565,224 bytes on mon.a and 1,617,472 bytes on mon.b. All other mon sockets had a Send-Q of 0.
* sessions: each quorum mon had one session from host C with entity "mon.?", authenticated=true, caps "allow *".
* Quorum was stable throughout the measurement, with no elections during it. The dispatch throttles were empty, there were no auth errors, every daemon keyring matched the auth database, and clocks were within 0.2 ms. The lifetime election epoch is 352,162, which is high for an ~8-week-old cluster and may be related.
* Kernel OOM kill of ceph-mon on mon.a: total-vm 260,819,836 kB, anon-rss 254,310,364 kB.
* Running "systemctl stop ceph-mon@c" on host C stopped the buffer_anon growth on both quorum mons.

Interpretation (unverified)

Equal send and receive message rates on a single messenger worker suggest a request/response loop between the mon on host C (probe, sync or bootstrap) and each quorum mon. The memory growth looks like messages queued on the lossless connection to C faster than C consumes them.

Not captured

* Message types. A debug_ms=1 sample was attempted, but the mon's log_file was not being written at the time, so nothing was captured.
* Logs, version and local monmap of the mon on host C.

Unfortunately the client didn't want to continue diagnostics once we'd identified the source of the issue and refreshed the mon.c. I've attached a sanitised copy of the diagnostics we ran to try and identify the issue. 

I've classified this as minor, because I've never seen it before and I doubt it's commonplace, but certainly worth rate-limiting in future builds.

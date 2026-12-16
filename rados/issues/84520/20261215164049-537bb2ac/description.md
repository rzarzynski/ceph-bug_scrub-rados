<pre>
An OSD and its internal Objecter share one MonClient, and so one "osdmap"
subscription. #71931 found that the Objecter's idle-tick map request (added
for #71261 in 7fe1e426663) can replace the OSD's subscription and leave the
OSD stuck down; 30b3baba4e0 fixed the case where the Objecter asks for an
older epoch than the one already subscribed. This is the other direction: the
Objecter is ahead of its OSD and asks for a newer epoch, skipping maps the OSD
still needs. The OSD then never asks for them, stays at its old epoch until it
is restarted, and if it is marked down meanwhile it never sees that and stays
down while its process runs.

1. Peer OSDs share newer maps on the internal Objecter's connection
   (objecter_messenger has only the Objecter as dispatcher), so the Objecter
   gets ahead of the OSD.
2. Once two ticks pass without a map request, Objecter::tick() calls
   _maybe_request_map(), which sets the shared subscription with
   monc->sub_want("osdmap", objecter_epoch + 1). The check 30b3baba4e0 added
   lets this through when no osdmap subscription is outstanding
   (monc->get_start("osdmap") == 0), so the request starts past the OSD's
   newest map.
3. OSD::osdmap_subscribe(epoch) records latest_subscribed_epoch = epoch before
   calling monc->sub_want_increment(), and records it even when that call
   refuses because the subscription already starts later. Nothing is sent, but
   the OSD believes it has asked for the epoch. (This check has been there
   since dd33360e5a4, for #21428; before that it compared with the map the OSD
   had.)
4. From then on every request for that epoch returns at
   "if (latest_subscribed_epoch >= epoch && !force_request) return;": the gap
   path in OSD::handle_osd_map() ("message skips epochs"), the YOU_DIED pings
   from peers, the heartbeat checks. latest_subscribed_epoch never goes down,
   and the Objecter's idle ticks keep subscribing from its own newer epoch, so
   the gap is never filled.

The OSD only gets behind its Objecter when the Objecter is talking to peer
OSDs while the maps change, which pool migration does a lot (copy-from and
reservation ops); test_health_warnings.sh in #71931 has little such traffic.
Seen in vstart clusters on vossi01 (6 OSDs) while a pool migration runs and a
random OSD is marked down every few seconds for 120s. An OSD was left behind,
process alive, in:
- main (56b84d82003, which has 7fe1e426663 and 30b3baba4e0): 0 of 5 runs
- pool migration fix pack 1 (05bb79265fb): 4 of 15
- fix pack 1 + fix pack 2 (f8d9389bf2d): 7 of 12
0 of 5 on main is not enough to say main is immune (at fix pack 1's rate it
would happen about one time in five).

What differs between the branches is how often the Objecter gets ahead of its
OSD. Counts over all six OSD logs of each kept run:

  run              OSD stuck  maps on the Objecter's  reservation  copy-from
                              own connection          ops sent     ops sent
  main             no          83                      111         27792
  main             no          42                      117         27153
  fix pack 1       no         203                      161         13645
  fix pack 1       no         171                      145         14947
  fix pack 1       yes (3)    209                     1819         26560
  fix pack 1       yes        231                      334         45056
  fix pack 1       yes        235                      313         27499
  fix pack 2       yes        230                      912         34765
  fix pack 2       yes (2)    218                      486         45828
  fix pack 2       no         199                      225         21806

Peers send newer maps on a connection when an op arrives on it with an older
epoch, so the maps on the Objecter's connection follow the ops sent while the
maps change. Copy-from traffic is about the same on every build; reservation
traffic is not. On main a source's reservation request is sent with
should_resend = false and dropped when the target's primary changes, so in this
test main's sources go quiet waiting for replies that never come. Fix pack 1
(dac32ae8180) resends the requests on target changes and retries on -EBUSY, and
fix pack 2 adds more retries (bdfae058cd8, f8d9389bf2d), so those ops go out
exactly while the maps change.

osd.3 (fix pack 1):

  13:54:51.354 osd.3 55 _committed_osd_maps 56..56
  13:54:53.947 osd.3.objecter ms_dispatch2 osd_map(57..57 src has 1..57)   (from osd.4)
  13:54:54.958 osd.3.objecter ms_dispatch2 osd_map(58..58 src has 1..58)   (from osd.4)
  13:54:56.205 osd.3.objecter tick: elapsed since last osdmap request 10s, stale_window 10s, epoch 59, monc->get_start(osdmap) 0
  13:54:56.205 osd.3.objecter tick: osdmap stale: 10s > 10s, maybe requesting map
  13:54:56.205 osd.3 --> mon mon_subscribe({osdmap=59})
  13:54:57.058 osd.3 56 handle_osd_ping osd.0 ... says i am down in 58
               (osdmap_subscribe(57): latest_subscribed_epoch = 57, but
               sub_want_increment(57) refuses; nothing is sent)
  13:54:58.934 osd.3 <== mon.0 osd_map(59..59 src has 1..59)
  13:54:58.935 osd.3 56 handle_osd_map message skips epochs 57..58
               (osdmap_subscribe(57) returns at the latest_subscribed_epoch
               check; nothing is sent)
  13:55:06.206 osd.3 --> mon mon_subscribe({osdmap=60})   (Objecter idle tick)
  ... every 10s the Objecter subscribes from its own epoch; nothing asks for 57 ...
  13:57:28.410 osd.3 56 handle_osd_map epochs [102,102], i have 56

Two other OSDs of that run were left the same way (osd.0 at 64, osd.2 at 58;
cluster at 102).

Affected: main, and tentacle from v20.2.0 (7fe1e426663 is in v20.2.0,
30b3baba4e0 in v20.2.1). Squid has neither yet (#71960 and #74151 are under
review), so it would become exposed with the #71261 backport.

Possible fixes (they combine):
- give the OSD's internal Objecter a hook, so that when it wants a newer map
  the OSD subscribes from its own newest map + 1 rather than the Objecter
  setting the shared subscription from its own epoch. The idle tick
  (7fe1e426663) made most of the requests seen here, but the laggy-op branch of
  Objecter::tick() and the "requesting missing epoch" path of
  Objecter::handle_osd_map() set it the same way. The Objecter still gets every
  map: OSD::handle_osd_map() passes it each map it applies. 30b3baba4e0's check
  does not cover this case: no subscription was outstanding.
- in OSD::osdmap_subscribe(), record latest_subscribed_epoch only when a
  request for that epoch was sent (sub_want_increment() returned true) or one
  is outstanding from no later than it (0 < monc->get_start("osdmap") <= epoch).
  The OSD's own gap request then gets out once the Objecter's subscription has
  been served, and the mon resends the skipped maps: Monitor::handle_subscribe()
  resets the session's osd_epoch when a subscription starts below it. In the
  trace above that is at 13:54:58.935.
- optionally, subscribe from at most superblock.get_newest_map() + 1 in
  OSD::osdmap_subscribe(), since request_osdmap_update(op->min_epoch) could
  make the same jump (not seen here: none of 672 such calls asked for more
  than one epoch ahead).
force_request does not help: with sub_want_increment() refused there is no new
subscription, and MonClient::_renew_subs() sends nothing.
</pre>

Raised by Claude Code (https://claude.com/claude-code).

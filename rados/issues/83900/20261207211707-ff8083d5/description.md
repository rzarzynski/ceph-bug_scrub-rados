When @mon_host@ contains DNS names and _any_ one of them fails to resolve, the client fails to build its initial monmap and does not connect at all, even though the other monitors in the list resolve and are reachable.

h2. How we hit it

In a Rook cluster, monitors are addressed through per-mon Kubernetes services. After a mon failover, @mon.e@ was replaced by @mon.f@, so the @ceph-mon-e@ service no longer existed. A client whose @ceph.conf@ still listed @ceph-mon-b.svc@, @ceph-mon-c.svc@ and @ceph-mon-e.svc@ in @mon_host@ failed to connect after a restart. We expected it to skip @ceph-mon-e.svc@, connect to @mon.b@ or @mon.c@, and get the current monmap (including @mon.f@) from there.

Observed on the latest squid release.

h2. Reproducer

Any @mon_host@ mixing a reachable monitor with a name that doesn't resolve, e.g.:

<pre>
mon_host = mon-a.ceph.invalid:6789,127.0.0.1:6789
</pre>

@MonMap::build_initial()@ fails with @-EINVAL@ and prints:

<pre>
server name not found: mon-a.ceph.invalid (Name or service not known)
unable to parse addrs in 'mon-a.ceph.invalid:6789,127.0.0.1:6789'
</pre>

h2. Cause

@resolve_addrs()@ in @src/common/addr_parsing.c@ resolves each name in the list with @getaddrinfo()@, and as soon as one lookup fails it frees what it has built so far and returns @NULL@:

<pre><code class="c">
r = getaddrinfo(tok, port_str, &hint, &res);
if (r < 0) {
  printf("server name not found: %s (%s)\n", tok, gai_strerror(r));
  free(new_str);
  free(buf);
  return 0;
}
</code></pre>

@MonMap::init_with_hosts()@ turns that into @-EINVAL@, and @MonMap::build_initial()@ returns the error immediately, so @MonClient::build_initial_monmap()@ fails.

The code is unchanged in squid, tentacle, umbrella and main. The crimson path (@MonMap::maybe_init_with_mon_host()@) is affected the same way, as is @mount.ceph@, which also uses @resolve_addrs()@.

h2. Proposed fix

Skip names that fail to resolve (still logging them), and only fail when none of the names could be resolved.

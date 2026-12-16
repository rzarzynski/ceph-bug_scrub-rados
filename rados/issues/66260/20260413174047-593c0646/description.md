h1. Problem description

<pre><code class="cpp">
  /**
   * gets the required minimum *client* version that can connect to the cluster.
   */
  ceph_release_t get_require_min_compat_client() const;
</code></pre>


### @main@ cluster, @ceph -w@ from @main@ + @ceph -w@ from @reef@
<pre>
[rzarzynski@o06 build]$ bin/ceph daemon mon.a sessions | jq  -jr '.[] | .name, "\t", .con_features, "\t", .con_features_hex, "\n"' | grep client                                                                  
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
client.?        4540701547738038271     3f03cffffffdffff
client.?        4540701547738038271     3f03cffffffdffff
client.?        4540138322906710015     3f01cfbffffdffff
</pre>
### enforcing @>= squid@ clients
<pre>
[rzarzynski@o06 build]$ bin/ceph osd set-require-min-compat-client squid
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
2024-05-24T13:05:03.122+0000 7f540283f700 -1 WARNING: all dangerous and experimental features are enabled.
2024-05-24T13:05:03.131+0000 7f540283f700 -1 WARNING: all dangerous and experimental features are enabled.
set require_min_compat_client to squid
[rzarzynski@o06 build]$ echo $?
0
[rzarzynski@o06 build]$ bin/ceph osd get-require-min-compat-client
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
2024-05-24T13:05:26.780+0000 7f06401e8700 -1 WARNING: all dangerous and experimental features are enabled.
2024-05-24T13:05:26.787+0000 7f06401e8700 -1 WARNING: all dangerous and experimental features are enabled.
squid
</pre>
### after the enforcement
The reef's @ceph -w@ is still perfectly able to connect to the squid cluster :-/
<pre>
[rzarzynski@o06 build]$ bin/ceph daemon mon.a sessions | jq  -jr '.[] | .name, "\t", .con_features, "\t", .con_features_hex, "\n"' | grep client
*** DEVELOPER MODE: setting PATH, PYTHONPATH and LD_LIBRARY_PATH ***
client.?        4540701547738038271     3f03cffffffdffff
client.?        4540701547738038271     3f03cffffffdffff
client.?        4540138322906710015     3f01cfbffffdffff
</pre>

h1. RCA

@OSDMap::require_min_compat_client@ from the very beginning (2017; see https://github.com/ceph/ceph/pull/14959) lacks the junction point with @features_required@ of messenger (please see e.g. @OSD::check_osdmap_features()@).

h1. Impact

We don't really have the machinery to let operators control which client version can connect to a cluster.

This shortcoming becomes more painful as the @pg-upmap-primary@ feature is built upon the assumption @require_min_compat_client@ truly enforces the version – turning the management commands on for @primary-upmap-primary@ solely depends on it.

Other features might be affected as well. However, this is just an addition to the primal absence of configurable client version control.

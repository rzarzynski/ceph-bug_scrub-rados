h3. Context

It has been reported by several users that @ceph config dump@ and @ceph config-key dump@ may expose sensitive information (Grafana admin password, RGW API keys, RBD mirror secrets, etc.). These users would prefer to have a dump that omits or redacts the secrets from that output (in a similar way as password inputs mask the remembered passwords).

<pre>
# ceph config-key dump
...
       "config-history/xx/+mgr/mgr/dashboard/RGW_API_ACCESS_KEY": "12345679ABCDEF",
...
</pre>

h3. Implementation proposal

Ceph options support "flags":https://github.com/ceph/ceph/blob/cac29ca70a76ddf7a04ee12aaf7ed2012cd12f22/src/common/options.h#L119-L127, so a new flag (e.g.: @FLAG_SECRET@) could be used to hint that a given option contains sensitive information and it therefore shouldn't be reproduced by default.

In order to still allow users to perform a complete dump of settings, a new command option should be specified (e.g.: @ceph config-key dump --include-secrets).

*Before:*
<pre>
# ceph config-key dump
...
       "config-history/xx/+mgr/mgr/dashboard/RGW_API_ACCESS_KEY": "*****************",
...
</pre>

*After:*
<pre>
# ceph config-key dump --secrets
...
       "config-history/xx/+mgr/mgr/dashboard/RGW_API_ACCESS_KEY": "12345679ABCDEF",
...

</pre>

h3. References
* https://tracker.ceph.com/issues/37503
* "Kubernetes secrets":https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/

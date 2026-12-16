Hello,

There is a profile called fs-client which includes read access to services pg, mds, mon and osd but it also allows the client to dump the full config db and cluster status as well as a lot of other mon 'allow r' type commands. Since cephx doesnt have a "deny" to narrow capabilities and there are no smaller capabilities (again, afaik) I would request such a feature.
It would then be easy to add caps to a client like:
mon 'allow profile fs-client, deny command "status", deny command "config"'
and so on... this could be used to harden/narrow the permissions for a client which i only want to access its sole share and nothing else.

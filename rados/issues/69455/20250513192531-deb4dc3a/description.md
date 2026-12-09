/a/yuriw-2024-12-13_17:23:13-upgrade:quincy-x-squid-release-distro-default-smithi/8035635
<pre>
"2024-12-14T21:00:00.000177+0000 mon.a (mon.0) 263 : cluster [WRN] osd.0 (root=default,host=smithi104) is down" in cluster log
</pre>

This is part of the cluster health that we forgot to ignore since we already ignore OSD_DOWN, but that exact string isn't in this message.

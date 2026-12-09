With a 14.2.11 cluster, I found a strange case where using the nautilus optimal tunables, the default choose_total_tries is not enough to find 3 OSDs for all PGs.
And some PGs are degraded but not shown as such!

Here is the tree:
<pre>
# ceph osd tree
ID  CLASS WEIGHT    TYPE NAME                               STATUS REWEIGHT PRI-AFF
-13               0 root drain
 -1       694.59943 root default
 -4       163.73932     room 0513-R-0050
-18        54.57977         rack RJ47
-17        54.57977             host p05151113613837
 76   hdd   2.72899                 osd.76                      up        0 1.00000
 85   hdd   2.72899                 osd.85                      up        0 1.00000
 86   hdd   2.72899                 osd.86                      up        0 1.00000
 87   hdd   2.72899                 osd.87                      up        0 1.00000
 93   hdd   2.72899                 osd.93                      up        0 1.00000
 94   hdd   2.72899                 osd.94                      up        0 1.00000
 95   hdd   2.72899                 osd.95                      up        0 1.00000
 96   hdd   2.72899                 osd.96                      up        0 1.00000
 97   hdd   2.72899                 osd.97                      up        0 1.00000
101   hdd   2.72899                 osd.101                     up        0 1.00000
102   hdd   2.72899                 osd.102                     up        0 1.00000
103   hdd   2.72899                 osd.103                     up        0 1.00000
104   hdd   2.72899                 osd.104                     up        0 1.00000
105   hdd   2.72899                 osd.105                     up        0 1.00000
106   hdd   2.72899                 osd.106                     up        0 1.00000
107   hdd   2.72899                 osd.107                     up        0 1.00000
108   hdd   2.72899                 osd.108                     up        0 1.00000
109   hdd   2.72899                 osd.109                     up        0 1.00000
110   hdd   2.72899                 osd.110                     up        0 1.00000
111   hdd   2.72899                 osd.111                     up        0 1.00000
-12        54.57977         rack RJ55
-11        54.57977             host p05151113748698
  0   hdd   2.72899                 osd.0                       up  1.00000 1.00000
  8   hdd   2.72899                 osd.8                       up  1.00000 1.00000
 14   hdd   2.72899                 osd.14                      up  1.00000 1.00000
 17   hdd   2.72899                 osd.17                      up  1.00000 1.00000
 19   hdd   2.72899                 osd.19                      up  1.00000 1.00000
 20   hdd   2.72899                 osd.20                      up  1.00000 1.00000
 21   hdd   2.72899                 osd.21                      up  1.00000 1.00000
 26   hdd   2.72899                 osd.26                      up  1.00000 1.00000
 30   hdd   2.72899                 osd.30                      up  1.00000 1.00000
 33   hdd   2.72899                 osd.33                      up  1.00000 1.00000
 34   hdd   2.72899                 osd.34                      up  1.00000 1.00000
 37   hdd   2.72899                 osd.37                      up  1.00000 1.00000
 42   hdd   2.72899                 osd.42                      up  1.00000 1.00000
 44   hdd   2.72899                 osd.44                      up  1.00000 1.00000
 45   hdd   2.72899                 osd.45                      up  1.00000 1.00000
 47   hdd   2.72899                 osd.47                      up  1.00000 1.00000
 52   hdd   2.72899                 osd.52                      up  1.00000 1.00000
 69   hdd   2.72899                 osd.69                      up  1.00000 1.00000
 72   hdd   2.72899                 osd.72                      up  1.00000 1.00000
 73   hdd   2.72899                 osd.73                      up  1.00000 1.00000
-22        54.57977         rack RJ57
-21        54.57977             host p05151113782262
112   hdd   2.72899                 osd.112                     up  1.00000 1.00000
113   hdd   2.72899                 osd.113                     up  1.00000 1.00000
114   hdd   2.72899                 osd.114                     up  1.00000 1.00000
115   hdd   2.72899                 osd.115                     up  1.00000 1.00000
116   hdd   2.72899                 osd.116                     up  1.00000 1.00000
117   hdd   2.72899                 osd.117                     up  1.00000 1.00000
118   hdd   2.72899                 osd.118                     up  1.00000 1.00000
119   hdd   2.72899                 osd.119                     up  1.00000 1.00000
120   hdd   2.72899                 osd.120                     up  1.00000 1.00000
121   hdd   2.72899                 osd.121                     up  1.00000 1.00000
122   hdd   2.72899                 osd.122                     up  1.00000 1.00000
123   hdd   2.72899                 osd.123                     up  1.00000 1.00000
124   hdd   2.72899                 osd.124                     up  1.00000 1.00000
125   hdd   2.72899                 osd.125                     up  1.00000 1.00000
126   hdd   2.72899                 osd.126                     up  1.00000 1.00000
127   hdd   2.72899                 osd.127                     up  1.00000 1.00000
128   hdd   2.72899                 osd.128                     up  1.00000 1.00000
129   hdd   2.72899                 osd.129                     up  1.00000 1.00000
130   hdd   2.72899                 osd.130                     up  1.00000 1.00000
131   hdd   2.72899                 osd.131                     up  1.00000 1.00000
 -5       530.86011     room 0513-S-0034
 -3       530.86011         rack SJ07
 -2       530.86011             host cephdata20b-106a771b77
  1   hdd  11.05959                 osd.1                       up  1.00000 1.00000
  2   hdd  11.05959                 osd.2                       up  1.00000 1.00000
  3   hdd  11.05959                 osd.3                       up  1.00000 1.00000
  4   hdd  11.05959                 osd.4                       up  1.00000 1.00000
  5   hdd  11.05959                 osd.5                       up  1.00000 1.00000
  6   hdd  11.05959                 osd.6                       up  1.00000 1.00000
  7   hdd  11.05959                 osd.7                       up  1.00000 1.00000
  9   hdd  11.05959                 osd.9                       up  1.00000 1.00000
 10   hdd  11.05959                 osd.10                      up  1.00000 1.00000
 11   hdd  11.05959                 osd.11                      up  1.00000 1.00000
 12   hdd  11.05959                 osd.12                      up  1.00000 1.00000
 13   hdd  11.05959                 osd.13                      up  1.00000 1.00000
 15   hdd  11.05959                 osd.15                      up  1.00000 1.00000
 16   hdd  11.05959                 osd.16                      up  1.00000 1.00000
 18   hdd  11.05959                 osd.18                      up  1.00000 1.00000
 22   hdd  11.05959                 osd.22                      up  1.00000 1.00000
 23   hdd  11.05959                 osd.23                      up  1.00000 1.00000
 24   hdd  11.05959                 osd.24                      up  1.00000 1.00000
 25   hdd  11.05959                 osd.25                      up  1.00000 1.00000
 27   hdd  11.05959                 osd.27                      up  1.00000 1.00000
 28   hdd  11.05959                 osd.28                      up  1.00000 1.00000
 29   hdd  11.05959                 osd.29                      up  1.00000 1.00000
 31   hdd  11.05959                 osd.31                      up  1.00000 1.00000
 32   hdd  11.05959                 osd.32                      up  1.00000 1.00000
 35   hdd  11.05959                 osd.35                      up  1.00000 1.00000
 36   hdd  11.05959                 osd.36                      up  1.00000 1.00000
 38   hdd  11.05959                 osd.38                      up  1.00000 1.00000
 39   hdd  11.05959                 osd.39                      up  1.00000 1.00000
 40   hdd  11.05959                 osd.40                      up  1.00000 1.00000
 41   hdd  11.05959                 osd.41                      up  1.00000 1.00000
 43   hdd  11.05959                 osd.43                      up  1.00000 1.00000
 46   hdd  11.05959                 osd.46                      up  1.00000 1.00000
 48   hdd  11.05959                 osd.48                      up  1.00000 1.00000
 49   hdd  11.05959                 osd.49                      up  1.00000 1.00000
 50   hdd  11.05959                 osd.50                      up  1.00000 1.00000
 51   hdd  11.05959                 osd.51                      up  1.00000 1.00000
 53   hdd  11.05959                 osd.53                      up  1.00000 1.00000
 54   hdd  11.05959                 osd.54                      up  1.00000 1.00000
 55   hdd  11.05959                 osd.55                      up  1.00000 1.00000
 56   hdd  11.05959                 osd.56                      up  1.00000 1.00000
 57   hdd  11.05959                 osd.57                      up  1.00000 1.00000
 58   hdd  11.05959                 osd.58                      up  1.00000 1.00000
 59   hdd  11.05959                 osd.59                      up  1.00000 1.00000
 60   hdd  11.05959                 osd.60                      up  1.00000 1.00000
 61   hdd  11.05959                 osd.61                      up  1.00000 1.00000
 62   hdd  11.05959                 osd.62                      up  1.00000 1.00000
 63   hdd  11.05959                 osd.63                      up  1.00000 1.00000
 64   hdd  11.05959                 osd.64                      up  1.00000 1.00000
</pre>

All of the osds in host p05151113613837 were marked out days ago and most PGs backfilled elsewhere.
And the OSDs in p05151113613837  can be up or down -- starting or stopping those osds doesn't affect what I'll write below.


Pools are 3x replicated with a simple rule to replicate across hosts from default root:
<pre>
pool 173 'cephfs_data' replicated size 3 min_size 2 crush_rule 0 object_hash rjenkins pg_num 256 pgp_num 256 last_change 342059 flags hashpspool,nodelete,nopgchange,nosizechange,selfmanaged_snaps stripe_width 0 compression_algorithm zstd compression_mode none application cephfs
pool 174 'cephfs_metadata' replicated size 3 min_size 2 crush_rule 0 object_hash rjenkins pg_num 256 pgp_num 256 last_change 342060 flags hashpspool,nodelete,nopgchange,nosizechange stripe_width 0 deep_scrub_interval 604800 pg_autoscale_bias 100 scrub_max_interval 604800 scrub_min_interval 86400 application cephfs
pool 179 'tapetest' replicated size 3 min_size 2 crush_rule 0 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 342062 lfor 0/303646/311385 flags hashpspool,nodelete,nopgchange,nosizechange stripe_width 0 application cta
pool 183 'eospps' replicated size 3 min_size 2 crush_rule 0 object_hash rjenkins pg_num 32 pgp_num 32 autoscale_mode on last_change 342063 lfor 0/300253/311387 flags hashpspool,nodelete,nopgchange,nosizechange,selfmanaged_snaps stripe_width 0 application eos
</pre>


Problem A:

Several PGs are stuck active+undersized+degraded and several other PGs are stuck active+clean+remapped:
:

<pre>
# ceph pg ls undersized
PG     OBJECTS DEGRADED MISPLACED UNFOUND BYTES       OMAP_BYTES* OMAP_KEYS* LOG  STATE                      SINCE VERSION         REPORTED        UP          ACTING      SCRUB_STAMP                DEEP_SCRUB_STAMP
173.11  128172   128172         0       0 35015262966           0          0 3099 active+undersized+degraded    2m 348705'44714700 348705:69588008  [16,45]p16  [16,45]p16 2021-02-01 23:14:07.895966 2021-01-30 18:40:12.078605
173.54  127846   127846         0       0 34763230317           0          0 3074 active+undersized+degraded    2m 348705'47023180 348705:68195726  [29,37]p29  [29,37]p29 2021-02-01 23:41:57.834821 2021-02-01 23:41:57.834821
173.da  127112   127112         0       0 35179867232           0          0 3070 active+undersized+degraded    2m 348705'45398574 348705:66752382  [15,69]p15  [15,69]p15 2021-02-01 15:51:20.605883 2021-01-29 18:54:59.173094
173.e1  127513   127513         0       0 35736987192           0          0 3022 active+undersized+degraded    2m 348705'46732368 348705:65452108 [62,123]p62 [62,123]p62 2021-02-01 19:38:59.001676 2021-01-26 15:45:15.061754
174.4b   18219    18219         0       0    12582912    37185174      75873 3058 active+undersized+degraded    2m 348660'13700480 348704:14796045 [62,127]p62 [62,127]p62 2021-02-01 11:00:17.618501 2021-01-26 00:50:47.631000
174.54   18161    18161         0       0     4194304    40213710      81595 3030 active+undersized+degraded    2m 348524'13523550 348704:14671548  [53,45]p53  [53,45]p53 2021-02-01 21:17:53.439965 2021-02-01 21:17:53.439965
174.8a   18174    18174         0       0     8388608    36977086      74759 3029 active+undersized+degraded    2m 348524'13526179 348704:14534279 [53,130]p53 [53,130]p53 2021-02-01 13:43:11.968673 2021-01-30 02:52:39.605898
</pre>

<pre>
# ceph pg ls remapped
...
179.6        1        0         1       0          22           0          0    0
 active+clean+remapped    8m   250376'293285  348710:1627158 [62,121]p62  [62,121,26]p62 2021-02-01 13:57:31.492398 2021-01-29 09:58:50.208557
179.e        4        0         4       0         608           0          0    0
 active+clean+remapped    8m   250376'293285  348710:1627170 [40,113]p40  [40,113,17]p40 2021-02-01 17:42:14.190548 2021-02-01 17:42:14.190548
183.12      14        0        14       0    54542336           0          0    0
 active+clean+remapped    8m    248986'46016    348710:85761 [49,129]p49   [49,129,0]p49 2021-02-01 15:51:49.357897 2021-01-26 01:36:48.023650
</pre>


Let's look at those active+clean+remapped PGs first. The peer_info for 179.e includes osd.17: https://termbin.com/oa1k
I don't know how to query which PGs an OSD thinks it owns (via the asok). 
But if I restart osd.17 then this PG becomes degraded:

<pre>
# ceph osd down 17
marked down osd.17.
# sleep 30
# ceph pg ls | grep 179.e
179.e        4        4         0       0         608           0          0    0         active+undersized+degraded   18s    250376'293285   348774:1627177       [5,113]p5       [5,113]p5 2021-02-01 17:42:14.190548 2021-02-01 17:42:14.190548
</pre>

So looks like the peer info is stale for that PG? I thought maybe the peer info is stale because the pools are idle -- but I ran some rados bench's on the relevant pools and the PGs stay active+clean+remapped until the osd in the stale peer info is restarted.


But then I restart osd.5 (the primary for PG 179.e), and then the PG switches back to active+remapped+clean!!

<pre>
# ceph pg ls | grep 179.e
179.e        4        4         0       0         608           0          0    0         active+undersized+degraded    6m    250376'293285   348780:1627183       [5,113]p5       [5,113]p5 2021-02-01 17:42:14.190548 2021-02-01 17:42:14.190548
# ceph osd down 5
marked down osd.5.
# sleep 30
# ceph pg ls | grep 179.e
179.e        4        0         4       0         608           0          0    0
    active+clean+remapped   26s    250376'293285   348787:1627195       [5,113]p5    [5,113,17]p5 2021-02-01 17:42:14.190548 2021-02-01 17:42:14.190548
</pre>


So that represents some very strange peering issue, doesn't it?

------------------

Problem B:

Those PGs really are undersized because crush can't find 3 OSDs.
But if I inject a crush map with `tunable choose_total_tries 200` then all of those strange PGs start backfilling, e.g. :

<pre>
174.8a   18174        0     16830       0     8388608    36977086      74759 3029 active+remapped+backfilling   63s 348524'13526179 348725:14537005 [53,130,33]p53 [53,130,102]p53 2021-02-01 13:43:11.968673 2021-01-30 02:52:39.605898
</pre>



Should we increase the default choose_total_tries ?

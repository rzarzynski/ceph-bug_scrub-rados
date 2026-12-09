I have pg's of hdd pools remapping, when I take out an ssd osd.

change crush reweight of ssd osd 33 to 0.0

[@ceph]# ceph pg dump | grep remappe | awk '{print $1}'| cut -d'.' -f1 |sort -u
dumped all
19
33
54
55
56

Later hdd pools remapping

17 - hdd replicated
19 
51
53 - hdd ec pool
54

Created the new ssd osd.33

[@ceph]# ceph pg dump | grep remappe | awk '{print $1}'| cut -d'.' -f1 |sort -u
dumped all
19
33
54
55
56

More info in this thread
https://www.mail-archive.com/ceph-users@ceph.io/msg06569.html

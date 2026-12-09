"ceph osd crush reweight-subtree <weight>" is a valuable command to set all OSDs within a certain subtree to a specified CRUSH weight. However when a subtree is comprised of multiple device classes (typically with different capacities for example when a host contains both HDDs and SSD OSDs) reweight-subtree is unusable as it would set all devices within that host to the same weight. I therefore think it would be useful to modify the command such that you could do something like the following:

"ceph osd crush reweight-subtree rack37 3.84 nvme" <- reweights all nvme within rack37 to 3.84 (but ignores other device classes)
"ceph osd crush reweight-subtree rack37 18.2 hdd" <- reweights all hdd within rack37 to 18.2 (but ignores other device classes)

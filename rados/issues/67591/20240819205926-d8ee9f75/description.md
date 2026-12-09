While troubleshooting an orchestrator problem (https://tracker.ceph.com/issues/67530) I found an inconsistency with crush map behavior between different Ceph tooling.

There appears to be a 'working' crush map that is the one seen by 'ceph osd getcrushmap' and 'ceph osd crush rm', and a 'shadow' crush map that appears to be visible to 'ceph report' and 'ceph osd crush dump'.

The 'working' crush map (which is missing the shadow 'deviceX' entries) is apparently used by ceph orch to determine what OSD id and name can be used, but the 'shadow' crushmap is used to actually create the OSD with the ID that is already taken by the 'deviceX' entry and thus can not be completed.

The result is, for example, that if one of these shadow device entries exists the ceph orchestrator's attempt to create the OSD fails, resulting in a broken (down, not part of a class or node) OSD.

As a summary: 
* All Ceph internal tooling should be in accord about the state of the CRUSH map
* Every request to get the crush map (ceph report, ceph osd crush dump, ceph osd getcrushmap etc) should produce the same result
* If a device is in the crush map  (e.g. "name": "device0") it should be removable by the standard procedure (ceph osd crush rm device0)

Example:
<pre><code class="yaml">
[root@ceph1 ~]# ceph osd crush dump
{
    "devices": [
        {
            "id": 0,
            "name": "device0"
        },
        {
            "id": 1,
            "name": "osd.1",
            "class": "ssd"
        },
        {
            "id": 2,
            "name": "osd.2",
            "class": "ssd"
        }
    }
</code></pre>

Note device0 in this output

For comparison the crushmap obtained with ceph osd getcrushmap:
# devices
device 1 osd.1 class ssd
device 2 osd.2 class ssd

Note the device 0 with name 'device0' is missing here.

When the device is addressed (e.g. ceph osd rm device0) the 'working' crushmap is addressed, hence the error 
[root@ceph1 ~]# ceph osd crush rm device0
device 'device0' does not appear in the crush map

The expected behavior would be
* The crushmap must look the same regardless of which tool is used to view or extract it
* Commands issued against the crushmap must be able to see the content of this one crushmap 
** e.g. even if the 'device0' behavior is intended the error should read something like: "Can not remove device0 from crush map, because <reason>", not "does not appear in the crush map"

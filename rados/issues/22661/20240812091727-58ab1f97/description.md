Observation:
--------------

It is observed that when a user executes the CLI without providing the value of osd-uuid then Segmentation fault (core dumped) occurs.

After some sanity check we found that it has no impact on other basic services  and fundamental functionalities of Ceph.

Execution Steps :
-------------------
    # ceph-osd -i 7 --mkfs --mkkey --osd-uuid

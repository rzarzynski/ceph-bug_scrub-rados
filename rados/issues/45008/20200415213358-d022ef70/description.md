ceph version: 14.2.5
OS:centos 7.6.1810
Procedure:
1, Create a rbd image.
2, Use rbd bench tool to write some data into the image.
3, Call 'systemctl start/stop ceph-osd@id.service' to start/stop the ceph-osd service that hold up the data of the image.
4, Repeat some times, the ceph-osd will assert on 'ceph_assert((sharded_in_flight_list.back())->ops_in_flight_sharded.empty())' in OpTracker::~OpTracker() when stop the ceph-osd service.

The calltrace list below:
       !52.png!

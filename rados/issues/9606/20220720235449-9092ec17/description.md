<pre>
ubuntu@vpm115:~$ sudo python ceph.py 
['{"prefix": "osd crush add-bucket", "type": "host", "name": "a7e06cd2-45a8-11e4-bf78-5254003aa6a0", "format": "json"}'] to mon
{'versions': {'osd_map': 53, 'pg_summary': '405c0c5d6700b861d74286f50516a4f9', 'mds_map': 1, 'mon_status': 36, 'health': '103c8b9adfecfbe6fba778fd6335e327', 'mon_map': 1, 'config': 'f60a9b20ef912e78e656c8da65ca8158'}, 'error_status': '', 'results': [None], 'fsid': 12345, 'error': False}
['{"prefix": "osd crush add", "args": ["host=a7e06cd2-45a8-11e4-bf78-5254003aa6a0"], "id": "1", "weight": 0.0, "format": "json"}'] to mon
{'versions': {'osd_map': 53, 'pg_summary': '405c0c5d6700b861d74286f50516a4f9', 'mds_map': 1, 'mon_status': 36, 'health': '103c8b9adfecfbe6fba778fd6335e327', 'mon_map': 1, 'config': 'f60a9b20ef912e78e656c8da65ca8158'}, 'error_status': '(22) Invalid argument', 'results': [], 'fsid': 12345, 'error': True}
</pre>

cranking the mon log gives:
2014-09-26 18:12:20.401645 7ff2d9256700 -1 bad boost::get: key id is not type long

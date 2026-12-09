<pre>
2024-06-04T19:26:25.439 INFO:tasks.cephfs_test_runner:======================================================================
2024-06-04T19:26:25.439 INFO:tasks.cephfs_test_runner:ERROR: test_create_rbd_in_data_pool (tasks.mgr.dashboard.test_rbd.RbdTest)
2024-06-04T19:26:25.439 INFO:tasks.cephfs_test_runner:----------------------------------------------------------------------
2024-06-04T19:26:25.439 INFO:tasks.cephfs_test_runner:Traceback (most recent call last):
2024-06-04T19:26:25.440 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/test_rbd.py", line 395, in test_create_rbd_in_data_pool
2024-06-04T19:26:25.440 INFO:tasks.cephfs_test_runner:    self.create_image('rbd', None, rbd_name, 10240, data_pool='data_pool')
2024-06-04T19:26:25.440 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/test_rbd.py", line 65, in create_image
2024-06-04T19:26:25.440 INFO:tasks.cephfs_test_runner:    return cls._task_post('/api/block/image', data)
2024-06-04T19:26:25.440 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/helper.py", line 445, in _task_post
2024-06-04T19:26:25.440 INFO:tasks.cephfs_test_runner:    return cls._task_request('POST', url, data, timeout, version=version,
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/helper.py", line 424, in _task_request
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:    raise Exception("Waiting for task ({}, {}) to finish timed out. {}"
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:Exception: Waiting for task (rbd/create, {'pool_name': 'rbd', 'namespace': None, 'image_name': 'test_rbd_in_data_pool'}) to finish timed out. {'executing_tasks': [{'name': 'rbd/create', 'metadata': {'pool_name': 'rbd', 'namespace': None, 'image_name': 'test_rbd_in_data_pool'}, 'begin_time': '2024-06-04T19:25:19.938970Z', 'progress': 0}], 'finished_tasks': [{'name': 'rbd/create', 'metadata': {'pool_name': 'rbd', 'namespace': None, 'image_name': 'test_rbd'}, 'begin_time': '2024-06-04T19:25:00.418419Z', 'end_time': '2024-06-04T19:25:00.429379Z', 'duration': 0.010959625244140625, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}, {'name': 'rbd/create', 'metadata': {'pool_name': 'rbd', 'namespace': None, 'image_name': 'coimg'}, 'begin_time': '2024-06-04T19:24:53.394152Z', 'end_time': '2024-06-04T19:24:53.426174Z', 'duration': 0.03202223777770996, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}, {'name': 'rbd/create', 'metadata': {'pool_name': 'rbd', 'namespace': None, 'image_name': 'cimg'}, 'begin_time': '2024-06-04T19:24:39.335855Z', 'end_time': '2024-06-04T19:24:39.356533Z', 'duration': 0.020678043365478516, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}, {'name': 'rbd/create', 'metadata': {'pool_name': 'rbd_iscsi', 'namespace': None, 'image_name': 'img2'}, 'begin_time': '2024-06-04T19:24:33.977307Z', 'end_time': '2024-06-04T19:24:33.990642Z', 'duration': 0.013335466384887695, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}, {'name': 'rbd/create', 'metadata': {'pool_name': 'rbd_iscsi', 'namespace': None, 'image_name': 'img1'}, 'begin_time': '2024-06-04T19:24:30.961088Z', 'end_time': '2024-06-04T19:24:32.979186Z', 'duration': 2.0180978775024414, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}, {'name': 'rbd/create', 'metadata': {'pool_name': 'rbd', 'namespace': None, 'image_name': 'img2'}, 'begin_time': '2024-06-04T19:24:30.942081Z', 'end_time': '2024-06-04T19:24:30.956452Z', 'duration': 0.014371156692504883, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}, {'name': 'rbd/create', 'metadata': {'pool_name': 'rbd', 'namespace': None, 'image_name': 'img1'}, 'begin_time': '2024-06-04T19:24:27.929308Z', 'end_time': '2024-06-04T19:24:29.948524Z', 'duration': 2.019216299057007, 'progress': 100, 'success': True, 'ret_value': None, 'exception': None}]}
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:----------------------------------------------------------------------
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:Ran 152 tests in 2239.762s
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:
2024-06-04T19:26:25.441 INFO:tasks.cephfs_test_runner:FAILED (errors=1)
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:======================================================================
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:ERROR: test_create_rbd_in_data_pool (tasks.mgr.dashboard.test_rbd.RbdTest)
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:----------------------------------------------------------------------
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:Traceback (most recent call last):
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/test_rbd.py", line 395, in test_create_rbd_in_data_pool
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:    self.create_image('rbd', None, rbd_name, 10240, data_pool='data_pool')
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/test_rbd.py", line 65, in create_image
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:    return cls._task_post('/api/block/image', data)
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/helper.py", line 445, in _task_post
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:    return cls._task_request('POST', url, data, timeout, version=version,
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:  File "/home/teuthworker/src/github.com_ceph_ceph-c_23f357eb5151de6dcefc9c55ae30e752d4990764/qa/tasks/mgr/dashboard/helper.py", line 424, in _task_request
2024-06-04T19:26:25.442 INFO:tasks.cephfs_test_runner:    raise Exception("Waiting for task ({}, {}) to finish timed out. {}"

</pre>

On my build machine which is a VM.  It passes on Jenkins. 

	[ RUN      ] test_client.full_bore_timing
	/home/dzafman/ceph/src/dmclock/test/test_test_client.cc:63: Failure
	Expected: (12000) > (milliseconds), actual: 12000 vs 12980
	timing suspiciously slow
	[  FAILED  ] test_client.full_bore_timing (12981 ms)
	[ RUN      ] test_client.paused_timing
	/home/dzafman/ceph/src/dmclock/test/test_test_client.cc:121: Failure
	Expected: (17000 - 500) > (milliseconds), actual: 16500 vs 17493
	timing suspiciously slow
	[  FAILED  ] test_client.paused_timing (17493 ms)

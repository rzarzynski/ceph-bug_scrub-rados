h3. Problem

ceph_test_msgr under valgrind --leak-check=full reports "definitely lost" AsyncConnection blocks, so a valgrind run with --error-exitcode fails, and the leaked connections (with their buffers) add to the test's memory use:

<pre>
134,752 (1,512 direct, 133,240 indirect) bytes in 1 blocks are definitely lost
138,896 (984 direct, 137,912 indirect) bytes in 1 blocks are definitely lost
138,896 (5,944 direct, 132,952 indirect) bytes in 1 blocks are definitely lost
definitely lost: 8,440 bytes in 3 blocks
</pre>

The leaks are in the test, not in the messenger. There are two causes:

# FakeDispatcher::Session holds a ConnectionRef, while the connection holds the session in its priv. The cycle is broken only in ms_handle_reset() and ms_handle_remote_reset(), which a connection that is marked down locally, or the loopback connection, never sees.
# The synthetic tests (SyntheticStressTest, SyntheticStressTest1, SyntheticInjectTest, SyntheticInjectTest2-5) never start the fixture messengers server_msgr and client_msgr. Every AsyncConnection holds a ref to itself through its tick handler until it is marked down, and ~AsyncMessenger never marks down the loopback connection. So the loopback connections of these never-started messengers are never freed. Every other test starts and shuts down the fixture messengers.

The Session ref has been there since the test was written; main, tentacle, squid and reef all have both causes.

h3. How to reproduce

<pre>
valgrind --leak-check=full ceph_test_msgr --gtest_filter='*SyntheticInjectTest/*'
</pre>

valgrind reports AsyncConnection blocks as definitely lost, allocated in MessengerTest::SetUp() (the loopback connections) and in create_connect().

h3. Fix

Drop the ConnectionRef from Session: nothing in the test uses it. In TearDown(), start and shut down a fixture messenger that was never started, before deleting it, as the other tests do. This is skipped when the test has failed, so a failed test ends in TearDown() as before.

The fix applies cleanly to tentacle and squid.

h3. Test results

valgrind --leak-check=full, secure mode, "definitely lost":

|_. test |_. before |_. after |
| secure subset (one run) | 8,440 bytes in 3 blocks | |
| SimpleTest | | 0 bytes in 0 blocks |
| SyntheticInjectTest | 1,968 bytes in 2 blocks (Session fix alone) | 0 bytes in 0 blocks |
| SyntheticStressTest | | 0 bytes in 0 blocks |

All three tests pass with the fix.

Found during investigation of cluster startup crashes following a fix for a OpTracker destructor race condition, the Monitor class creates a full Monitor object (with an OpTracker) during cluster startup ceph-mon --mkfs, which doesn't need operation tracking.
For an example of why this can be problematic, this heavy initialization can cause the OpHistory service thread to be created but not started before the program exits, leading to a segfault if the destructor attempts to join a thread that was never started. See related issues.

/home/szuraski/ceph/src/common/Thread.cc: 173: ceph_abort_msg("join on thread that was never started")

Call Stack:
1. ceph-mon --mkfs starts
2. Monitor object created (line 531 in ceph_mon.cc)
   └─> OpTracker created with OpHistory
       └─> OpHistoryServiceThread created (but may not start)
3. mon.mkfs() runs
4. store.close() (line 537)
5. return 0; (line 540) ← PROGRAM EXITS
6. Monitor destructor runs
   └─> OpTracker destructor runs
       └─> history.on_shutdown() called (New addition - See Related Issues)
           └─> Attempts to join thread that never started → Segfault

Findings:

The Monitor::mkfs() method at src/mon/Monitor.cc:6163 is tightly coupled to the full Monitor runtime infrastructure. The --mkfs operation at src/ceph_mon.cc:531 creates a complete Monitor object just to call one initialization method:
* Monitor mon(g_ceph_context, g_conf()->name.get_id(), &store, 0, 0, &monmap);
* r = mon.mkfs(osdmapbl);

What mkfs() actually needs:
* CephContext
* MonitorDBStore
* MonMap
* Keyring handling

Extras it gets:
* Full OpTracker with background threads
* Messenger infrastructure (passed as NULL, but still in constructor)
* Paxos state machines (lines 248-260 in Monitor.cc)
* All PaxosService monitors (OSDMonitor, MDSMonitor, etc.)
* Timers, finishers, thread pools
* Admin socket hooks
* Logging infrastructure

Short term solution included in the related issues, add a defensive thread start check in OpHistory::on_shutdown() to handle early exit scenarios, such as during cluster startup invoking mkfs.

Some more optimal solution options to look into:
* Create a lightweight MonitorInitializer class for mkfs operations
* Make mkfs() a static method that doesn't require full Monitor construction
* ... something even better

Goal: Eliminate the creation of unnecessary runtime infrastructure (OpTracker, background threads, Paxos, messengers) during the --mkfs initialization, preventing thread lifecycle issues and reducing startup overhead. This architectural improvement would separate initialization utilities from daemon operations.

this is commonl used enough that it is probably classified as a performance/usability regression.  we should parallelize.

IMO ideal would be behavior similar to pdsh:

* ^C: show who we are still waiting on
* ^C again within 1 second: abort

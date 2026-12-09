I have recently run tests to quantify effects of a PG peering on other PG(s) sharing the same primary OSD host. So for example given PG (1,0,3) entering the peering state on OSD 1 measure the effects of that process on another PG(s) (let’s say 1,3,2). Since both have OSD 1 as the primary that same OSD daemon process will be responsible for both initiating/coordinating peering for the first PG and serving client I/O requests for the second PG. The following steps detail the process of setting up the test vstart cluster measuring the peering impact. I was targeting 2 vstart clusters: one had ceph-osd binaries with various delays injected (5-30 sec, ::sleep() call added at the end of PeeringState::Peering::Peering(my_context ctx)) to keep PGs in a prolonged peering state while the other didn’t have the delays.

1. Start the vstart cluster:
@cd build/
MON=1 MDS=0 RGW=1 OSD=5 ../source/ceph-src/src/vstart.sh -d -n -x@

2. Create a testpool with a number of PGs:
@bin/ceph osd pool create testpool 16 16@

3. Verify testpool has 3-way replicated setup:
@bin/ceph osd pool ls detail | grep testpool@
and look for replicated stat to confirm.

4. Generate objects using the provided flood_pgs.sh below. You can use this command to watch the object distribution across PGs as it runs:
@watch -n 1 -d "bin/ceph pg ls | awk '{print \$1, \$2, \$11}'"@

5. List all PGs using
@bin/ceph pg ls@
command.

6. Pick one PG as a target for peering and the other as the target for the provided fetch_pg_objects.sh script below. Make sure to pick 2 PGs that share the same primary OSD.
Run pg_reeper.sh and fetch_pg_objects.sh scripts at the same time. At the end of the run fetch_pg_objects.sh script prints out the average get-time for objects in the target PG. For example assuming peering PG id=5.0, non-peering PG=5.7 and pool name=testpool:
@./pg_repeer.sh 5.0
./fetch_pg_objects.sh 5.7 test pool@

In my testing I've observed the following:
* The impact of the peering is there but it is not uniformly distributed as most requests remain unaffected with only a small percentage of requests bearing the brunt of the delays. 
* Injecting a 30 seconds delay results in double the average latency for GET requests for non-peering-PG. The impact is proportional to the amount of delays.
* All/multiple PGs sharing the same primary OSD are impacted by one PG's peering delays; should multiple PGs experience peering delays the effect is most likely cumulative.

My expectation was that the impact would be negligible but it is actually noticeable and I believe that there might be room for improvement.


*flood_pg.sh*
<pre><code class="shell">
#!/bin/bash
for i in {1..10000}; do
        echo "writing obj$i"
        echo "very loooooooooong object$i value" | bin/rados -p testpool put obj$i -
done
</code></pre>

*pg_reeper.sh*
<pre><code class="shell">
#!/bin/bash
PG="$1"
for i in {1..75}; do
        echo "Re-peering PG $1 for $i time"
        bin/ceph pg repeer --pgid $PG
done
</code></pre>

*fetch_pg_objects.sh*
<pre><code class="shell">
#!/bin/bash
# Usage ./fetch_pg_objects.sh <pgid> <pool> 
PGID="$1"
POOL="$2"
if [[ -z "$PGID" || -z "$POOL" ]]; then
        echo "Usage $0 <pgid> <pool>"
        exit 1
fi
total_time=0
slowest=0
fastest=1000000000
count=0
#List objects in PG and get each one
while read -r object; do
        if [[ "$object" == obj* ]]; then
                echo "Fetching object $object"
                start_time=$(date +%s%3N)
                bin/rados -p "$POOL" get "$object" "$object"
                end_time=$(date +%s%3N)
                duration=$((end_time-start_time))
                echo "Time: ${duration} ms"
                if (( duration > slowest )); then
                        slowest=$((duration))
                elif (( duration < fastest)); then
                        fastest=$((duration))
                fi
                total_time=$((total_time + duration))
                count=$((count + 1))
        fi
done < <(bin/rados --pgid "$PGID" -p "$POOL" ls)
echo "Objects fetched: $count"
if (( count > 0 )); then
        echo "Average time: $((total_time / count)) ms"
        echo "Fastest: $fastest ms"
        echo "Slowest: $slowest ms"
else
        echo "No matching objects fetched"
fi
</code></pre>

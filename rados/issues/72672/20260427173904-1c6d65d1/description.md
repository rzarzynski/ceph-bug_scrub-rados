h3. Original BZ

https://bugzilla.redhat.com/show_bug.cgi?id=2266578

h3. Problem

A customer created a custom crush rule with a device type specified. When the customer later renamed a bucket in their cluster, the custom crush rule that referenced the bucket name was not changed in the crush map, and `crushtool` truncated as it tried to dump the crush map.

h3. Steps to Reproduce

Check out the latest main branch:

<pre>
$ git fetch origin
$ git checkout main
$ git reset --hard origin/main
</pre>

Start a vstart cluster:

<pre>
$ cd ceph
$ ninja vstart
$ ../src/vstart.sh --debug --new -x --localhost --bluestore
</pre>

Pick a bucket name from your cluster to modify. In this case, I’ll choose “folio01”, the host:

<pre>
$ ./bin/ceph osd crush tree
ID  CLASS  WEIGHT   TYPE NAME         
-1         0.29576  root default      
-3         0.29576      host folio01
 0    ssd  0.09859          osd.0     
 1    ssd  0.09859          osd.1     
 2    ssd  0.09859          osd.2
</pre>

Create a crush rule with the bucket you chose:

<pre>
$ ./bin/ceph osd crush rule create-replicated test_rule folio01 host ssd
</pre>

Generate a crush map:

<pre>
$ ./bin/ceph osd getcrushmap -o crush
$ ./bin/crushtool -d crush -o crush.txt
</pre>

Dump the contents. Note that there are no problems (i.e. odd truncation) at the end of the file. It is working as expected:

<pre>
$ cat crush.txt
...
...
# rules
rule replicated_rule {
	id 0
	type replicated
	step take default
	step choose firstn 0 type osd
	step emit
}
rule test_rule {
	id 1
	type replicated
	step take folio01 class ssd
	step chooseleaf firstn 0 type host
	step emit
}

# end crush map
</pre>

Rename the bucket:

<pre>
$ ./bin/ceph osd crush rename-bucket folio01 folio01-2
</pre>

Generate a crush map:

<pre>
$ ./bin/ceph osd getcrushmap -o crush
$ ./bin/crushtool -d crush -o crush.txt
</pre>

Dump the contents. Notice that this time, the output truncates too early when we reach the part of test_rule that references the renamed bucket:

<pre>
$ cat crush.txt
...
...
...
# rules
rule replicated_rule {
	id 0
	type replicated
	step take default
	step choose firstn 0 type osd
	step emit
}
rule test_rule {
	id 1
	type replicated
	step take [lflores@folio01 build]$ 
</pre>

Dumping the rule in the ceph cluster shows that the rule has also not been updated with the new bucket name (the item_name should be “folio01-2~ssd”):

<pre>
$ ./bin/ceph osd crush rule dump test_rule
{
    "rule_id": 1,
    "rule_name": "test_rule",
    "type": 1,
    "steps": [
        {
            "op": "take",
            "item": -4,
            "item_name": "folio01~ssd"
        },
        {
            "op": "chooseleaf_firstn",
            "num": 0,
            "type": "host"
        },
        {
            "op": "emit"
        }
    ]
}
</pre>

h2. Notes

Note that it is important to specify device class (i.e. ssd) in the crush rule to reproduce the issue. When device class is not specified upon crush rule creation, the rule is properly updated when the bucket name is changed. However, when the device class *is* specified upon rule creation, the rule is not properly updated after changing the bucket name.

h2. Questions / Corner Cases

1. What happens if we specify the wrong device type in a crush rule?

The command errors out, like this. In this case, there are no “hdd” devices in the cluster, so the type is not accepted. This is out of scope of this issue, but a good question to answer:

<pre>
$ ./bin/ceph osd crush rule create-replicated test_rule folio01 host hdd
Error EINVAL: device class hdd does not exist
</pre>

2. What is the expected behavior here? (i.e. should the crush rule be updated under the hood, or should the user be notified to manually update the crush rule).

I suspect that it should be updated under the hood, but it would be good to confirm with someone on this.

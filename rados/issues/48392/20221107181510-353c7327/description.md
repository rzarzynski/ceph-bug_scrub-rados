I'm trying to set up a new OSD. I'm having some issues with the rollback not performing properly.
When "ceph-volume lvm prepare fails" it issues a "ceph osd purge-new" command which has a "--keyring" parameter leading to a valid file.
However, immediately after I see a "no such file or directory" error with a different list of files. Looks like the "--keyring" was ignored.

Here is the output:

<pre><code class="text">
root@pve2:/dev# ceph-volume lvm prepare --bluestore --data /dev/sda --block.db /dev/loop1
Running command: /usr/bin/ceph-authtool --gen-print-key
Running command: /usr/bin/ceph --cluster ceph --name client.bootstrap-osd --keyring /var/lib/ceph/bootstrap-osd/ceph.keyring -i - osd new e5e4e2e8-3705-4406-881c-e58b1223a6c3
Running command: /sbin/vgcreate --force --yes ceph-b48a4b34-5075-48fc-9dd5-c1aca872d741 /dev/sda
 stdout: Physical volume "/dev/sda" successfully created.
 stdout: Volume group "ceph-b48a4b34-5075-48fc-9dd5-c1aca872d741" successfully created
Running command: /sbin/lvcreate --yes -l 4291583 -n osd-block-e5e4e2e8-3705-4406-881c-e58b1223a6c3 ceph-b48a4b34-5075-48fc-9dd5-c1aca872d741
 stdout: Logical volume "osd-block-e5e4e2e8-3705-4406-881c-e58b1223a6c3" created.
--> blkid could not detect a PARTUUID for device: /dev/loop1
--> Was unable to complete a new OSD, will rollback changes
Running command: /usr/bin/ceph --cluster ceph --name client.bootstrap-osd --keyring /var/lib/ceph/bootstrap-osd/ceph.keyring osd purge-new osd.0 --yes-i-really-mean-it
 stderr: 2020-11-29 17:49:52.497 7f9ef33f3700 -1 auth: unable to find a keyring on /etc/ceph/ceph.client.bootstrap-osd.keyring,/etc/ceph/ceph.keyring,/etc/ceph/keyring,/etc/ceph/keyring.bin,: (2) No such file or directory
2020-11-29 17:49:52.497 7f9ef33f3700 -1 AuthRegistry(0x7f9eec081d88) no keyring found at /etc/ceph/ceph.client.bootstrap-osd.keyring,/etc/ceph/ceph.keyring,/etc/ceph/keyring,/etc/ceph/keyring.bin,, disabling cephx
 stderr: purged osd.0
-->  RuntimeError: unable to use device
</code></pre>

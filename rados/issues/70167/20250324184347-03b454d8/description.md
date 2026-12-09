`ceph fs dump` command looks for another keyring fails, and then proceeds to use the keyring specified by us in --keyring "$KEYRING"

To bypass these errors and force ceph fs dump to look for our specified keyring, we have to place the --keyring option in the CEPH_ARGS variable and export it, so that ceph fs dump can use it in this context. This makes the ceph command to use our argument as its first keyring option and not as a backup option.


Example:
This command is failing 

```
ceph fs dump -n "mds.$MDS_ID" --mon-host="$ROOK_CEPH_MON_HOST" --mon-initial-members="$ROOK_CEPH_MON_INITIAL_MEMBERS" --keyring "$KEYRING" --format json
```
with error

```
2025-02-05T13:51:35.190+0000 7fe51e5e1700 -1 AuthRegistry(0x7fe518064ab8) no keyring found at /var/lib/ceph/mds/ceph-kube-cephfs-a/keyring, disabling cephx
```


But the below way it worked
```
export CEPH_ARGS="--keyring $KEYRING"
ceph fs dump -n "mds.$MDS_ID" --mon-host="$ROOK_CEPH_MON_HOST" --mon-initial-members="$ROOK_CEPH_MON_INITIAL_MEMBERS" --format json
```

Reference:
https://github.com/rook/rook/issues/15373

It seems the issue is coming from: https://github.com/rook/rook/issues/15373#issuecomment-2671860190

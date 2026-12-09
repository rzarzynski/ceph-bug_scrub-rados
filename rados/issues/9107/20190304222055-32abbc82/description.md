Currently, there is no corresponding "delete" feature that allows a user to delete a user from a keyring. We should have a feature like:

ceph-authtool /etc/ceph/ceph.keyring -d client.ringo

Where the user client.ringo, the corresponding keys and caps entries get deleted from the keyring. Presently, the user must do this manually.

h3. Problem

msgr2 @secure@ mode encrypts every connection with AES-128-GCM, and there is no way to choose a longer key.  Some deployments have a policy that requires 256-bit keys for data in transit (government and regulated users; BSI TR-02102 "advisable" for long-term protection), so today they cannot meet it with msgr2 at all.

h3. Proposal

Add a connection mode @secure-aes256@ (@CEPH_CON_MODE_SECURE_AES256@, 0x3) that uses AES-256-GCM.  It is self-contained and does not depend on the key exchange or key update work of #83664, so it can be backported on its own.

* Only the key length differs from @secure@: nonce, tag and block size are the same, so the frame format, padding and epilogue do not change.The 64-byte connection secret is laid out as key || rx nonce || tx nonce (32 + 12 + 12 bytes).
* Each direction gets its own key, derived from the key in the connection secret: @K(0) = HKDF-SHA384(salt = 0^32, ikm = K, "ceph msgr2 key update" || direction || le64(0))@ (direction 0 = client to server, 1 = server to client).  The two nonce sequences of a connection start at independent random values; with a key per direction the counter alone keeps every (key, nonce) pair unique, as NIST SP 800-38D 8.2.1 and BSI TR-02102-1 3.1.2 ask.  This derivation is part of the wire format of the mode, so every implementation (userspace, kernel client) must do it from the start. @secure@ keeps its shared key.
* No new feature bit.  A peer that does not know the mode never offers or picks it, so @ms_*_mode = secure-aes256 secure crc@ falls back to @secure@ against older daemons and clients, and a cluster that lists only @secure-aes256@ refuses them.
* The mode id 0x3 was agreed with the TLS-mode work (which moves to 0x4).
* Kernel client: @ms_mode=secure-aes256@ and @prefer-secure-aes256@ (rbd map accepts the same values); the libceph patch follows separately.
* For 256-bit strength end to end, the entity keys must be @aes256k@ CephX keys too (the connection secret is sent wrapped by the CephX session key).

h3. Changes (PR 74488, first five commits)

# msg/async: add the secure-aes256 connection mode
# rbd: accept secure-aes256 for kernel maps
# test: cover the secure-aes256 connection mode (unittest_crypto_onwire, unittest_frames_v2, unittest_auth, a secure-aes256 variant of ceph_test_msgr)
# qa: test the secure-aes256 connection mode (msgr2-secure-modes suite, workunit rados/test_msgr2_secure_modes.sh)
# doc: document the secure-aes256 connection mode

h3. Testing

On these five commits alone (no key exchange, no key update):

* unit tests, ceph_test_msgr including the secure-aes256 variant, make check
* userspace clusters with every mode secure-aes256, secure only, the mixed list and defaults; clients and daemons checked from the admin socket to use AES-256-GCM in both directions
* interoperation with main (older peers fall back to secure, or are refused by a secure-aes256-only cluster) and with the full PR (key exchange and key update on both sides)
* kernel client (cephfs and krbd) with every ms_mode, restarts, socket failure injection, xfstests -g quick

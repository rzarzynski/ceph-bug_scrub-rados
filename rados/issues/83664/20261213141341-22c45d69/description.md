h3. Problem

msgr2 secure mode has gaps that operators with strict data-in-transit policies (government and regulated users, BSI TR-02102, CNSA 2.0) keep asking about:

# There is no forward secrecy. The server picks the connection secret and sends it encrypted with the CephX session key, which in turn is protected by service secrets and entity keys. Anyone who records traffic and later obtains an entity key or a service's rotating secret can walk that chain offline and decrypt everything recorded.
# A forward-secret exchange based on classical elliptic curves alone does not protect recorded traffic against a future quantum computer ("harvest now, decrypt later"). CephX is purely symmetric, so a quantum computer by itself does not reveal msgr2 traffic, but it would remove a classical forward-secrecy layer.
# A secure connection keeps one key for its whole life, which can be days for the connections between daemons. TLS 1.3 has KeyUpdate for this, and BSI TR-02102-1 (section 3.3) recommends a key update scheme for long-lived keys.
# A review of CephX against BSI TR-02102-1 found authenticators that are too short (a 64-bit challenge response, 64-bit challenges), MAC checks that are not constant-time, authenticators in logs, and challenges from a non-cryptographic generator.

The AES-256-GCM connection mode @secure-aes256@ is tracked separately in #84312, so that it can be backported on its own.

h3. Proposal

Keep CephX and the frame format, and add negotiated, opt-in pieces.

*1. A forward-secret, post-quantum key exchange in AUTH_REQUEST / AUTH_DONE*, gated by a new msgr2 banner feature bit (@KEY_SHARE@, bit 2). The client sends a fresh key share of every group it accepts; the server picks one and answers with a single share. The shared secret Z is mixed into the CephX connection secret S with CatKDF (ETSI TS 103 744, clause 8.2.3, HKDF instantiation), so the result is never weaker than today's key, and the stream key needs both S and Z.

!1-key-derivation.png!

The banners and all key shares are pre-auth frames covered by AUTH_SIGNATURE, so a man in the middle cannot strip the bit or remove or replace a share unnoticed. No extra round trip:

!2-handshake.png!

*2. Groups negotiated by id.* Each key share carries a u16 group id. The server takes the first group of its own @ms_pfs_groups@ that the client offered and ignores the rest, including groups it does not know, so a new group needs no new feature bit and a weakened group can be dropped by configuration alone.

|_. id |_. name |_. client / server share |_. shared secret |_. notes |
| 1 | @mlkem1024@ | 1568 / 1568 bytes | 32 bytes | ML-KEM-1024 alone (FIPS 203), as CNSA 2.0 names it; opt-in, userspace only |
| 2 | @secp384r1mlkem1024@ | 1665 / 1665 bytes | 80 bytes | P-384 + ML-KEM-1024, the TLS 1.3 group of the same name (draft-ietf-tls-ecdhe-mlkem); FIPS-approved algorithms only; *default* |
| 3 | @secp256r1mlkem768@ | 1249 / 1153 bytes | 64 bytes | P-256 + ML-KEM-768, the TLS 1.3 group of the same name; FIPS-approved algorithms only; opt-in, userspace only |

A hybrid stays secure as long as either half holds. CatKDF uses the hash of the ETSI parameter set for the hybrids, SHA-384 for @secp384r1mlkem1024@ (HKDFwSHA384_P384_ML-KEM-1024) and SHA-256 for @secp256r1mlkem768@ (HKDFwSHA256_P256_ML-KEM-768), and, for @mlkem1024@, SHA-384 in @secure-aes256@ and SHA-256 in @secure@ mode. Userspace uses OpenSSL >= 3.5; groups the build cannot use are skipped, and with an older OpenSSL @prefer@ connects without a key exchange and @require@ refuses. The kernel client implements only @secp384r1mlkem1024@, on top of the lib/crypto P-384 and ML-KEM hybrid API that Eric Biggers plans (libceph would be its first in-kernel user).

!3-hybrid-kem.png!

*3. Key update*, gated by a second banner bit (@KEY_UPDATE@, bit 3). Either side of a secure connection replaces the key of the direction it sends in with a @KEY_UPDATE {period, salt}@ control frame, without a new handshake: @K(t+1) = HKDF-H(salt, K(t), "ceph msgr2 key update" || direction || t)@, the TR-02102-1 scheme, with H = SHA-384 for AES-256-GCM and SHA-256 for AES-128-GCM. The old key is wiped, the nonce counter goes on, and peers without the bit keep one key per connection.

!6-key-update.png!

*4. CephX hardening.*

* MAC checks (aes256k HMAC tags, msgr2 AUTH_SIGNATURE) compare in constant time; failed checks no longer log the correct authenticator; the monitor and client challenges come from the CSPRNG instead of @std::default_random_engine@.
* @cephx_require_version@ (and the @cluster@ / @service@ variants) take a new value 3: the monitor then requires the full HMAC-SHA256 challenge response instead of the 64-bit folded one, sends 128-bit challenges, and every service challenges authorizers with 128 bits too. The default stays 2, so older clients and kernels keep working; at 3 they, and entities with legacy @aes@ keys, are refused. Set it in the global section so that every daemon reads it.

New options (startup only):

* @ms_pfs = off (default) | prefer | require@
* @ms_pfs_groups@: groups in order of preference, default @secp384r1mlkem1024@; @mlkem1024@ for deployments that must not use a hybrid, @secp256r1mlkem768@ for those that ask for it by name (less CPU, but not CNSA 2.0).
* @ms_key_update_bytes@ (default 64 GiB) and @ms_key_update_interval@ (default 1 hour); 0 turns a trigger off.
* @cephx_require_version = 3@ (see above).

Kernel client / @rbd device map@: @ms_pfs=@ and @ms_pfs_groups=secp384r1mlkem1024@; @rbd device map@ refuses other group names.

The messenger dump shows the negotiated mode, cipher, key exchange group, key update support and key periods per connection.

h3. Compatibility

Everything is negotiated per connection. Old and new daemons, clients and kernels interoperate; @require@ refuses only secure connections that end up without a key exchange, crc connections are never affected. Default configuration behaves exactly as today: @ms_pfs@ is off and @cephx_require_version@ stays 2.

!4-negotiation.png!

The key exchange costs CPU once per connection and 2.4 to 3.3 KB on the wire; the data path is unchanged. The P-384 half of the default group is the expensive part; for comparison, the key agreement of each scheme, both sides, on one core:

!5-handshake-cost.png!

h3. Status

PR https://github.com/ceph/ceph/pull/74488: 5 commits for @secure-aes256@ (#84312), then 9 commits for this tracker (key exchange, key update, CephX hardening x3, rbd, tests, qa, doc). The libceph patches follow on the kernel list once the lib/crypto P-384 / hybrid API is available.

Tested on KVM guests (KASAN + lockdep kernel for the kernel client): unit tests incl. ETSI CatKDF known-answer tests, group-id and old-name checks and a key-share fuzz; @ceph_test_msgr@ in a secure variant with key updates; group choice by the server's preference, no common group under @prefer@ and @require@, old group names, OLD (main) clients and clusters; man-in-the-middle rewriting of the banners and key shares (dropping the P-384 hybrid share, keeping only ML-KEM-1024, adding an unknown group, a short or cut share): all refused; 30-minute soaks with socket failure injection and key updates every 64 KiB (userspace and kernel, CephFS and krbd, no corruption); xfstests on the kernel client; @cephx_require_version@ 3 with old and new clients.

h3. Open questions

* Kernel dependency on the planned lib/crypto P-384 and hybrid API.
* AUTH_SIGNATURE stays HMAC-SHA256 (128-bit security after the exchange); a SHA-384 variant could follow.
* Relation to a future TLS 1.3 or PSP transport: this does not block either.

Related: #84312 (msgr2 secure-aes256), #11049 (msgr: optionally encrypt messenger session, 2015)

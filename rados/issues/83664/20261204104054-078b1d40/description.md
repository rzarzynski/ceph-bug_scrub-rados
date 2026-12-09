h3. Problem

msgr2 secure mode has two gaps that operators with strict data-in-transit policies keep asking about:

# The stream cipher is AES-128-GCM only. Some compliance regimes (government and regulated users) require 256-bit keys for data in transit.
# There is no forward secrecy. The server picks the connection secret and sends it encrypted with the CephX session key, which in turn is protected by service secrets and entity keys. Anyone who records traffic and later obtains an entity key or a service's rotating secret can walk that chain offline and decrypt everything recorded.

A third concern was raised in review: an ephemeral key exchange based on X25519 alone is not safe against a future quantum computer. CephX is purely symmetric, so a quantum computer by itself does not reveal msgr2 traffic, but it would remove the forward-secrecy layer that an X25519 exchange adds.

h3. Proposal

Keep CephX and the frame format, and add three negotiated, opt-in pieces.

*1. A connection mode @secure-aes256@ (AES-256-GCM).* Same 64-byte connection secret, nonce and tag sizes as @secure@, so the frame layout does not change. A peer that does not know the mode never picks it, so @secure-aes256 secure crc@ falls back to @secure@ against older peers without a feature bit.

*2. Ephemeral key shares in AUTH_REQUEST / AUTH_DONE*, gated by a new msgr2 banner feature bit (@KEY_SHARE@). The client sends one key share per group it accepts; the server picks one and answers with a single share. The shared secret is mixed into the CephX connection secret with HKDF-SHA256 (the CephX secret is the salt), so the result is never weaker than today's key.

!1-key-derivation.png!

The banners and all key shares are pre-auth frames covered by AUTH_SIGNATURE, so a man in the middle cannot strip the bit or remove or replace a share unnoticed. No extra round trip:

!2-handshake.png!

*3. Key exchange groups negotiated by id, including post-quantum hybrids.* Each key share carries a u16 group id. The server takes the first group of its own @ms_pfs_groups@ that the client offered and ignores the rest, including groups it does not know, so a new group needs no new feature bit and a weakened group can be dropped by configuration alone.

|_. id |_. name |_. client / server share |_. notes |
| 1 | @x25519@ | 32 / 32 bytes | classical only |
| 2 | @xwing@ | 1216 / 1120 bytes | X25519 + ML-KEM-768, draft-connolly-cfrg-xwing-kem |
| 3 | @secp256r1mlkem768@ | 1249 / 1153 bytes | P-256 + ML-KEM-768, the TLS 1.3 group of the same name (draft-ietf-tls-ecdhe-mlkem); FIPS-approved algorithms only |

Both hybrids stay secure as long as either half holds. Userspace uses OpenSSL >= 3.5 (X-Wing built from its primitives, SecP256r1MLKEM768 from OpenSSL's TLS implementation); groups the build cannot use are skipped. The kernel client offers X25519 and, with the lib/crypto ML-KEM/X-Wing series posted by Eric Biggers (not merged yet; libceph would be its first in-kernel user), X-Wing.

!3-xwing-kem.png!

New options (startup only):

* @ms_*_mode@ lists accept @secure-aes256@.
* @ms_pfs = off (default) | prefer | require@
* @ms_pfs_groups@: groups in order of preference, default @xwing x25519@. Listing only hybrids together with @ms_pfs = require@ accepts only post-quantum key exchanges; FIPS deployments use @secp256r1mlkem768@.

Kernel client / @rbd device map@: @ms_mode=secure-aes256@ and @prefer-secure-aes256@, @ms_pfs=@, @ms_pfs_groups=@ (groups separated by @:@).

The messenger dump shows the negotiated mode, cipher and key exchange per connection.

h3. Compatibility

Everything is negotiated per connection. Old and new daemons, clients and kernels interoperate; @require@ refuses only secure connections that end up without a key exchange, crc connections are never affected. Default configuration behaves exactly as today.

!4-negotiation.png!

h3. Status

PR https://github.com/ceph/ceph/pull/74488 (userspace, 10 commits); the libceph patches will be posted to the kernel list. Tested on a VM (KASAN + lockdep kernel for the kernel client): unit tests incl. the X-Wing test vectors, a SecP256r1MLKEM768 cross-check and a key-share fuzz, @ceph_test_msgr@ in a new secure variant, group choice by the server's preference, unknown and duplicate group names, post-quantum-only and FIPS-only servers, rolling-upgrade and old-client/old-kernel interop, 30-minute soaks with socket failure injection (userspace and kernel, CephFS and krbd, no corruption), and man-in-the-middle rewriting of the banners and the key shares (removing the X-Wing share, keeping only X25519, adding an unknown group): all refused.

The hybrids cost under 0.1 ms of CPU more than X25519 once per connection, and 2.3-2.4 KB on the wire; the data path is unchanged apart from the cipher. For comparison, the key agreement each system uses per connection (OpenSSL 3.5.5, one core, both sides):

!5-handshake-cost.png!

h3. Open questions

* Key lifetime: like @secure@, a connection keeps one key for its whole life. Rekeying long-lived connections (e.g. a KEY_UPDATE frame ratcheting the key with HKDF) is left to a follow-up.
* Kernel dependency on the unmerged lib/crypto ML-KEM/X-Wing series.
* Relation to a future TLS 1.3 or PSP transport: this does not block either.

Related: #11049 (msgr: optionally encrypt messenger session, 2015; the basic encryption it asked for became msgr2 secure mode)

h2. Summary

Ceph clients running on macOS fail to connect to Linux-based Ceph clusters over IPv6 due to inconsistent address family encoding and decoding between platforms.

The issue affects both Messenger v1 and Messenger v2, with different failure modes:

* Messenger v1 repeatedly reconnects until authentication times out.
* Messenger v2 aborts during the HELLO handshake in entity_addr_t::set_port().

The issue was discovered while using native macOS builds of librados and librbd with QEMU to access an existing Ceph cluster over IPv6.

h2. Environment

* Client OS: macOS 26.6.2 (Apple Silicon, arm64)
* Compiler: Apple Clang 21.0.0
* Ceph client: Development branch (vampire), based on commit 2b5de74aa8d with macOS portability patches
* Server OS: Linux
* Network: IPv6
* Messenger protocols: msgr1 and msgr2
* Client application: qemu-img with native librbd support

h2. Steps to reproduce

# Build librados and librbd natively on macOS.
# Configure ceph.conf with an IPv6 monitor address.
# Attempt to access an RBD image using a client linked against these libraries.

For Messenger v1:

<pre>
[global]
mon_host = v1:[2001:db8::1]:6789
</pre>

For Messenger v2:

<pre>
[global]
mon_host = v2:[2001:db8::1]:3300
</pre>

Run the following command with a valid Ceph configuration and credentials:

<pre>
qemu-img info -f rbd \
'rbd:rbd/test-image:id=test:conf=/etc/ceph/ceph.conf:keyring=/etc/ceph/ceph.client.test.keyring:client_mount_timeout=10:log_to_stderr=true:debug_monc=10:debug_ms=10'
</pre>

h2. Actual behavior

h3. Messenger v1

The TCP connection succeeds and the client sends its banner. However, the client fails to decode the IPv6 address advertised by the monitor and rejects the connection during peer address validation.

Representative log output:

<pre>
handle_client_banner_write connect write banner done: v1:[2001:db8::1]:6789/0

handle_server_banner_and_identify connect claims to be - not v1:[2001:db8::1]:6789/0

monclient(hunting): continuing hunt
monclient(hunting): authenticate timed out after 10

error connecting: Operation timed out
</pre>

In the observed environment, all three monitors were reachable over TCP. All 45 connection attempts failed at the same peer address validation step within a 10-second interval.

h3. Messenger v2

The client aborts while processing the HELLO frame received from the monitor.

Representative crash output:

<pre>
src/msg/msg_types.h: In function 'void entity_addr_t::set_port(int)'
src/msg/msg_types.h: 373: ceph_abort_msg("abort() called")

1: ProtocolV2::handle_hello()
2: ProtocolV2::handle_frame_payload()
3: ProtocolV2::handle_read_frame_dispatch()
4: ProtocolV2::_handle_read_frame_epilogue_main()
5: ProtocolV2::_handle_read_frame_segment()
6: ProtocolV2::run_continuation()
7: AsyncConnection::process()
8: EventCenter::process_events()

Abort trap: 6
</pre>

h2. Expected behavior

Ceph clients on macOS should correctly encode and decode IPv6 addresses when communicating with Linux peers, complete the Messenger handshake, authenticate successfully, and access the cluster using either Messenger protocol.

h2. Root cause

The numeric value of AF_INET6 differs across operating systems.

|_. Platform |_. AF_INET |_. AF_INET6 |
| Linux | 2 | 10 |
| macOS | 2 | 30 |
| Windows | 2 | 23 |
| FreeBSD | 2 | 28 |

Ceph uses Linux address family values in its wire format.

The existing implementation already handles the IPv6 address family mismatch in several Windows-specific code paths. However, the equivalent conversion is missing on macOS and FreeBSD.

For legacy address encoding, the BSD/macOS implementation handles the different sockaddr layout, including the additional ss_len field, but copies the native address family value without translating it to the Linux wire representation.

For MSG_ADDR2 encoding, the address family translation is guarded by _WIN32. The single-address decoding path in entity_addrvec_t::decode() also assigns the wire address family directly.

Consequently, when a macOS client receives an IPv6 address encoded by a Linux peer, it interprets the wire value 10 directly instead of translating it to the native AF_INET6 value 30.

This results in two different failure modes:

* In ProtocolV1::handle_server_banner_and_identify(), the decoded peer address is invalid and fails the peer address comparison.
* In ProtocolV2::handle_hello(), the decoded address reaches entity_addr_t::set_port() with an unrecognized address family, triggering ceph_abort().

The same mismatch also affects outgoing IPv6 addresses encoded by macOS clients.

h2. Affected source files

* src/msg/msg_types.h
* src/msg/msg_types.cc

h2. Proposed fix

Introduce shared address family conversion helpers to translate between native address family values and the Linux wire representation.

Apply the conversion consistently to:

* Legacy sockaddr_storage encoding and decoding.
* MSG_ADDR2 entity_addr_t encoding and decoding.
* Single-address decoding in entity_addrvec_t::decode().

Preserve the existing Linux wire format and IPv4 behavior.

h2. Verification

A local fix has been implemented and tested.

* All 11 address unit tests passed, including a new regression test that verifies the exact IPv6 wire family bytes for both legacy and MSG_ADDR2 encoding.
* The original macOS client reproduced the Messenger v1 IPv6 handshake failure against a simulated Linux peer.
* The patched client successfully completed the IPv6 address exchange.
* Messenger v2.0 and v2.1 HELLO handshake tests successfully reached the authentication request stage without aborting.
* The patched macOS client successfully connected to a real Linux-based Ceph cluster over IPv6 and retrieved RBD image metadata.
* qemu-nbd successfully exported an RBD image through a Unix domain socket, and an NBD client successfully queried the image metadata.

IPv4 handshake tests also continued to pass.

h2. Additional information

The issue is likely to affect other non-Linux platforms where the native AF_INET6 value differs from Linux and the corresponding address family translation is missing.

FreeBSD is potentially affected based on source code inspection, although runtime verification has only been performed on macOS.

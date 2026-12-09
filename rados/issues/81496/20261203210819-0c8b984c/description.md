## Problem

With MDS daemons running Tentacle (20.2.0) or main, a pre-Quincy `ceph` CLI
(e.g. Pacific 16.2.x ceph-common on Python 3.6) crashes on any `ceph tell mds.*`
command before sending it:

```
$ ceph tell 'mds.*' version
Traceback (most recent call last):
  File "/usr/bin/ceph", line 1310, in <module>
    retval = main()
  File "/usr/bin/ceph", line 1230, in main
    sigdict = parse_json_funcsigs(outbuf.decode('utf-8'), 'cli')
  File "/usr/lib/python3.6/site-packages/ceph_argparse.py", line 991, in parse_json_funcsigs
    cmd['sig'] = parse_funcsig(cmd['sig'])
  File "/usr/lib/python3.6/site-packages/ceph_argparse.py", line 940, in parse_funcsig
    **kwargs))
  File "/usr/lib/python3.6/site-packages/ceph_argparse.py", line 811, in __init__
    self.instance = self.t(**self.typeargs)
TypeError: __init__() got an unexpected keyword argument 'positional'
```

`ceph tell osd.N ...`, mon and mgr commands from the same client work.

## Root cause

- For `tell`, the CLI first sends `get_command_descriptions` to the daemon.
  On OSD/MDS this is served by `GetdescsHook` in `src/common/admin_socket.cc`,
  which calls `dump_cmd_and_help_to_json()` with `CEPH_FEATURES_ALL` instead
  of the requesting connection's features.
- `dump_cmd_to_json()` already omits `"positional"` (and sends `req` as a string)
  for peers without `SERVER_QUINCY`, but that guard never fires on this path.
  The mon (`Monitor.cc`) and mgr (`DaemonServer.cc`) already pass the peer's
  features; only the admin-socket tell path does not.
- The MDS `quiesce db` command uses the `--` separator, so its options are
  emitted with `"positional": false`. No OSD tell command uses `--`, which is
  why only MDS is affected.
- Pre-Quincy `ceph_argparse.parse_funcsig()` forwards unknown descriptor keys
  to the arg type's constructor (`CephString(positional=...)`), raising
  `TypeError`. One unparsable command breaks every `tell mds.*` command.

## Reproduce

1. vstart with an MDS from main:
   `MON=1 MGR=1 OSD=1 MDS=1 FS=1 ../src/vstart.sh -n -d -x --localhost`
2. Pacific client: `quay.io/ceph/ceph:v16.2.15` (Python 3.6.8), `--net=host`.
   A vstart cluster also needs an old-format key for it
   (`ceph-authtool --gen-print-key` in the v16 image, then `ceph auth import`)
   and `ceph mon set auth_allowed_ciphers aes256k,aes`.
3. `ceph -n client.pacific tell 'mds.*' version` -> traceback above.

## Proposed fix

In `AdminSocket::do_tell_queue()`, pass `m->get_connection()->get_features()`
into `execute_command()`, and have it answer `get_command_descriptions` using
those features. Local admin-socket requests (`ceph daemon ...`) keep using
`CEPH_FEATURES_ALL`. A unit test (`unittest_admin_socket`) covers both encodings.

Verified on vstart with the Pacific 16.2.15 CLI: before the fix,
`tell mds.* version` gives the traceback above; after, it and
`tell mds.a quiesce db --query` succeed.

## Workaround

Use a Quincy (17.x) or newer `ceph` CLI.

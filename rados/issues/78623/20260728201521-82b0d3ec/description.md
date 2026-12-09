When EIO flag is enabled for a pool, the ceph pg # query commands errors out with "JSONDecodeError("Expecting value", s, err.value) from None"

Steps to reproduce:
1. Create a pool with default config
2. Run ceph pg <pgid> query
3. ceph osd pool set testpool eio true
set pool 2 eio to true
4.  Run ceph pg <pgid> query

Actual results:

<pre><code class="c">
[root@aartivm-0 ~]# ceph pg 2.1c query
Couldn't parse JSON : Expecting value: line 1 column 1 (char 0)
Traceback (most recent call last):
  File "/usr/bin/ceph", line 1335, in <module>
    retval = main()
  File "/usr/bin/ceph", line 1255, in main
    sigdict = parse_json_funcsigs(outbuf.decode('utf-8'), 'cli')
  File "/usr/lib/python3.9/site-packages/ceph_argparse.py", line 1006, in parse_json_funcsigs
    raise e
  File "/usr/lib/python3.9/site-packages/ceph_argparse.py", line 1003, in parse_json_funcsigs
    overall = json.loads(s)
  File "/usr/lib64/python3.9/json/init.py", line 346, in loads
    return _default_decoder.decode(s)
  File "/usr/lib64/python3.9/json/decoder.py", line 337, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
  File "/usr/lib64/python3.9/json/decoder.py", line 355, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
</code></pre>


Expected results:

ceph pg 9.0 query
<valid pg details>

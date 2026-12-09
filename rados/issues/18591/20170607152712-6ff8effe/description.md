# ./bin/ceph -v
ceph version 11.1.0-6210-gfcb8df1 (fcb8df1b57a9fcff75fa7496485f2ac5e85e7973)

# ./bin/ceph osd pool ls detail | grep erasure
pool 2 'testpool' erasure size 5 min_size 4 crush_ruleset 1 object_hash rjenkins pg_num 8 pgp_num 8 last_change 31 flags hashpspool stripe_width 4128

+*RESULT*+
# ./bin/rados -p testpool put 16MiB_OBJ /tmp/16M 

# ./bin/rados -p testpool put 8MiB_OBJ /tmp/8M 

# ./bin/rados -p testpool put 4MiB_OBJ /tmp/4M 

# ./bin/rados -p testpool put 2MiB_OBJ /tmp/2M 

# ./bin/rados -p testpool put --striper 4MiB_STRIPED /tmp/4M

# ./bin/rados -p testpool put --striper 2MiB_STRIPED /tmp/2M

# ./bin/rados -p testpool put --striper 8MiB_STRIPED /tmp/8M
_*error putting testpool/8MiB_STRIPED: (95) Operation not supported*_

# ./bin/rados -p testpool put --striper 16MiB_STRIPED /tmp/16M 
_*error putting testpool/16MiB_STRIPED: (95) Operation not supported*_

+*But there are:*+
# ./bin/rados -p testpool ls | egrep '8MiB_STRIPED|16MiB_STRIPED'
16MiB_STRIPED.0000000000000001
16MiB_STRIPED.0000000000000002
8MiB_STRIPED.0000000000000001
16MiB_STRIPED.0000000000000000
8MiB_STRIPED.0000000000000000

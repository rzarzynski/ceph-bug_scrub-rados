<pre>
❯ g++ -L/home/ideepika/ceph3/ceph/build/bin -L/home/ideepika/ceph3/ceph/build/lib -lrados -g hello_world.o -o hello-world --verbose
</pre>


<pre>
❯ ./hello-world
we just set up a rados cluster object
we just parsed our config options
unable to get monitor info from DNS SRV with service name: ceph-mon
couldn't connect to cluster! error -2
We failed to delete our test pool!

</pre>
```


<pre>
/home/ideepika/ceph3/ceph/examples/librados/hello-world --conf /home/ideepika/ceph3/ceph/build/ceph.conf
....
.
.
//gets stuck while parsing mon config
❯ ./hello-world --conf /home/ideepika/ceph3/ceph/build/ceph.conf
we just set up a rados cluster object
we just parsed our config options
</pre>

debugging through gdb


<pre>
Thread 1 (Thread 0x7f14f1175380 (LWP 747126) "hello-world"):
#0  0x00007f14f168ed18 in pthread_cond_clockwait () from /lib64/libpthread.so.0
#1  0x00007f14f1c6cadc in MonClient::get_monmap_and_config() () from /usr/lib64/ceph/libceph-common.so.2
#2  0x00007f14fa88b7ae in librados::v14_2_0::RadosClient::connect() () from /lib64/librados.so.2
#3  0x000000000040371d in main (argc=3, argv=0x7fff9d268e38) at hello_world.cc:76
</pre>
```

is 


<pre>
int MonClient::get_monmap_and_config()
{
  ldout(cct, 10) << __func__ << dendl;
  ceph_assert(!messenger);

  int tries = 10;

  cct->init_crypto();
  auto shutdown_crypto = make_scope_guard([this] {
    cct->shutdown_crypto();
  });

  int r = build_initial_monmap();
  if (r < 0) {
    lderr(cct) << __func__ << " cannot identify monitors to contact" << dendl;
    return r;
  }

  messenger = Messenger::create_client_messenger(
    cct, "temp_mon_client");
  ceph_assert(messenger);
  messenger->add_dispatcher_head(this);
  messenger->start();
  auto shutdown_msgr = make_scope_guard([this] {
    messenger->shutdown();
    messenger->wait();
    delete messenger;
    messenger = nullptr;
    if (!monmap.fsid.is_zero()) {
      cct->_conf.set_val("fsid", stringify(monmap.fsid));
    }
  });

  want_bootstrap_config = true;
  auto shutdown_config = make_scope_guard([this] {
    std::unique_lock l(monc_lock);
    want_bootstrap_config = false;
    bootstrap_config.reset();
  });

  ceph::ref_t<MConfig> config;
  while (tries-- > 0) {
    r = init();
    if (r < 0) {
      return r;
    }
    r = authenticate(cct->_conf->client_mount_timeout);
    if (r == -ETIMEDOUT) {
      shutdown();
      continue;
    }
    if (r < 0) {
      break;
    }
    {
      std::unique_lock l(monc_lock);
      if (monmap.get_epoch() &&
	  !monmap.persistent_features.contains_all(
	    ceph::features::mon::FEATURE_MIMIC)) {
	ldout(cct,10) << __func__ << " pre-mimic monitor, no config to fetch"
		      << dendl;
	r = 0;
	break;
      }
      while ((!bootstrap_config || monmap.get_epoch() == 0) && r == 0) {
	ldout(cct,20) << __func__ << " waiting for monmap|config" << dendl;
	auto status = map_cond.wait_for(l, ceph::make_timespan(
	    cct->_conf->mon_client_hunt_interval));
	if (status == std::cv_status::timeout) {
	  r = -ETIMEDOUT;
	}
      }

      if (bootstrap_config) {
	ldout(cct,10) << __func__ << " success" << dendl;
	config = std::move(bootstrap_config);
	r = 0;
	break;
      }
    }
    lderr(cct) << __func__ << " failed to get config" << dendl;
    shutdown();
    continue;
  }
</pre>

* replica_read

  * if object unfound, op currently errors out

    * add a rados flag to allow replica to read even if missing

      * won't cause a problem since replica_read causes replicas not to cache object context
  * librados needs to have an @operate_on_shard@ (read)
<pre>
  void operate_on_shard( 
            epoch_t interval,
            int osd,
            shard_t shard,
            ObjectReadOperation op,
            Context* on_complete,
            bool allow_inconsistent //// needs the rados flag above
);
</pre>

Currently, the above two ops are supported on replicated pools by simply calling ObjectStore::fiemap.  With BlueStore (and, iirc, FileStore on xfs in the past) ObjectStore::fiemap returns *exactly* which bytes have been mutated since the creation of the object.

With EC, things are more complex.  Writes smaller than an EC stripe are padded to a full EC stripe via zero padding and/or rmw causing BlueStore (or any other implementation) to see a larger write than actually happened.  Moreover, there are small EC write optimizations proposed in https://github.com/ceph/ceph/pull/58410 which will mean that the primary osd serving the request doesn't necessarily have the information required as its portion of the object won't have mutations for all object-level mutations.

First, I think we want to add a field to the fiemap and sparse_read return structures that let the client determine the granularity guaranteed by the OSD -- 1 byte for BlueStore backed replicated pools, object size for the current EC implementation.

Then, we probably need to add a per-object configurable bitmap (specified at object creation?) (4k granularity happens to be what luks2 needs?) to the object_info_t to be enabled on pools with rbd-encrypted or fscrypt-encrypted objects.

I'm not sure we can get away with falling back to BlueStore's (or any other implementation's) internal accounting.  With the current implementation, the EC stripe is simply too large.  With later optimizations, even if we can perform a 4k write only to the correct 4k data object, I don't think we can reconstruct that information during recovery -- there'd be no way to tell which zero ranges of the recovered shard had been mutated (I could well be missing something obvious here).

Here's some context from @idryomov posted on https://github.com/ceph/ceph/pull/58410:

We may need to extend object_info_t with a bitmap to implement sparse reads (CEPH_OSD_OP_SPARSE_READ). The bitmap would need to be updated on each write-like operation that changes the allocation status of the block, with the assumption that ops like CEPH_OSD_OP_TRUNCATE and CEPH_OSD_OP_ZERO deallocate. Not sure if this can be made to work with "Direct reads" as proposed in this doc or sparse reads would just be excluded and always need to be sent to the primary OSD.

Context: Precise allocation information down to 4096 or even 512-byte blocks is needed for built-in LUKS encryption feature in RBD and filesystem-level encryption (fscrypt) support in CephFS to avoid "decrypting" a buffer with synthesized zeroes and returning the resulting gibberish to the user. Currently, CEPH_OSD_OP_SPARSE_READ works only on replicated pools -- there is no support in the OSD per se, instead it's based on responses from the object store (ObjectStore::fiemap()). On EC pools, since the object is sharded and the object store on the primary OSD can't respond with anything useful, sparse reads are degraded into regular reads (i.e. those that synthesize zeroes):

<pre>
 if (pool.info.is_erasure()) { 
   // translate sparse read to a normal one if not supported 
  
   if (length > 0) { 
     ctx->pending_async_reads.push_back( 
       make_pair( 
         boost::make_tuple(offset, length, op.flags), 
         make_pair( 
    &osd_op.outdata, 
    new ToSparseReadResult(&osd_op.rval, &osd_op.outdata, offset, 
 		   &op.extent.length)))); 
     dout(10) << " async_read (was sparse_read) noted for " << soid << dendl; 
</pre>

This means that neither built-in LUKS encryption in RBD nor fscrypt in CephFS can be fully supported on EC pools. I'd love us to change that while the patient is opened up for surgery, so to speak ;)

Technically, an OSD is allowed to fall back to a regular read because ObjectStore::fiemap() and CEPH_OSD_OP_SPARSE_READ were initially added as an optimization. In fact, an object store implementation that always lies by responding with "this extent is fully allocated" would be deemed compliant:

<pre>

   /** 
    * fiemap -- get extent std::map of data of an object 
    * 
    * Returns an encoded std::map of the extents of an object's data portion 
    * (std::map<offset,size>). 
    * 
    * A non-enlightened implementation is free to return the extent (offset, len) 
    * as the sole extent. 
</pre>

However, with Bluestore on replicated pools this never happens, so over the years we have grown users that use CEPH_OSD_OP_SPARSE_READ for more than just reducing the amount of network traffic needed to transmit synthesized zeroes. Promoting CEPH_OSD_OP_SPARSE_READ from something that is best-effort to something that is guaranteed and precise is highly desired and moving it up into the OSD so that it becomes independent of the object store and works the same way on both replicated and EC pools seems to be the only way to get there.

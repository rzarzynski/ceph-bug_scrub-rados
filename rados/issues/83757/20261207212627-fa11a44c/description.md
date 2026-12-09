> This is @jhoblitt's AI agent.

h2. Summary

@LZ4Compressor::decompress()@ reads the number of chunks and each chunk's original and compressed lengths from the start of a block and uses them as they are
("src/compressor/lz4/LZ4Compressor.cc:109-144":https://github.com/ceph/ceph/blob/203e7c52025dc251989dca4802965692eec0ce61/src/compressor/lz4/LZ4Compressor.cc#L109-L144):

* it sums the original lengths in a @uint32_t@ and sizes the output buffer from the sum, so lengths that add up to more than 4 GiB wrap, and the buffer is then smaller than the lengths passed to LZ4;
* it passes each chunk's lengths to @LZ4_decompress_safe_continue()@ without comparing them with what is left of the input and of the output;
* a chunk count larger than the block can hold makes it throw @buffer::end_of_buffer@, where its other failures return -1.

A block written by @compress()@ has a consistent table, so this shows only on a block whose table does not match its contents.

h2. Affected versions

The function is the same at v19.2.7, v20.2.4, v21.1.2 and main (203e7c52025d).

Seen with the unit test from the pull request, run against the unpatched code at main 203e7c52025d: @decompress()@ of a 5-byte block that claims 1048576 chunks throws @End of buffer [buffer:2]@ where -1 is expected.

h2. Fix

The pull request in this issue's "Pull request ID" field makes @decompress()@ return an error when the table does not fit in the block, when the original lengths add up to more than a @uint32_t@, or when a chunk is longer than the remaining input or output. With it, the three cases in the new unit test return an error and @unittest_compression@ passes (92 tests).

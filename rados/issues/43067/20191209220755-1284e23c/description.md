When Ceph is built without support for CPU feature SSE4_1  (HAVE_INTEL_SSE4_1), the CMake build system does not link ZlibCompressor with the ISA-L GZIP library.  However, the ZlibCompressor is still built with the isal_compress function, which references the non-existent ISA-L GZIP library.  This causes the unittest_compression test to fail, due to the error: 'undefined symbol: isal_deflate'.

To fix this, in the ZlibCompressor.cc file, the two lines which read '#if __x86_64__ && defined(HAVE_BETTER_YASM_ELF64)'....   just add the ' && defined(HAVE_INTEL_SSE4_1)' test to the end.  That is sufficient to make the unittest_compression test pass.

This affects Ceph 12.2.12 and Git master.

I attached a patch with the fix.

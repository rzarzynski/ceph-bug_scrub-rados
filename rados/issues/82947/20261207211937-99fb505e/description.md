@libceph_zstd.so@ statically links the bundled zstd but exports all 290 @ZSTD_*@ symbols. Daemons also load the distro @libzstd.so.1@ through libcurl, so the plugin's calls bind to the distro library: with @LD_DEBUG=bindings@, every zstd entry point the plugin calls resolves to @/lib/x86_64-linux-gnu/libzstd.so.1@ (1.5.5 on Ubuntu 24.04).

The bundled version is effectively unused, so updating the @src/zstd@ submodule doesn't change what daemons run.

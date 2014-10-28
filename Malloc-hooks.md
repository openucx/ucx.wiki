UCX includes a library called 'libucxmalloc' which replaces libc's allocator by a more HPC-friendly implementation.
The library should be preloaded with LD_PRELOAD, if libucx is loaded with `dlopen()`, to avoid allocations libc.

Some features it should provide:

* Allocate memory backed by huge pages.
* Provide hooks for mapping/unmapping segments.
* Map memory with MAP_SHARED instead of MAP_ANON, so processes on same node could access it.
* Remap .data/.bss with MAP_SHARED.

The library is located in `src/tools/hook`.

External references:

* [Glibc malloc hooks](http://stackoverflow.com/questions/17803456/an-alternative-for-the-deprecated-malloc-hook-functionality-of-glibc)
* [Valgrind malloc hooks](http://code.google.com/p/valgrind-variant/source/browse/trunk/valgrind/coregrind/m_replacemalloc/vg_replace_malloc.c#1175)

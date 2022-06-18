UCX includes the libucm library, which provides methods to intercept events which map and unmap memory to/from the current process. These may be used by transports to optimize their handling of user-allocated memory, for example:
 - Maintain memory registration cache (and get notification when cached memory is unmapped)
 - Modify the way memory is allocated (e.g hugepages, MAP_PRIVATE vs MAP_SHARED)

### Events API

libucm API allows registering for the following events:
<table>
<tr><td>UCM_EVENT_MMAP</td><td>mmap() is called</td></tr>
<tr><td>UCM_EVENT_MUNMAP</td><td>munmap() is called</td></tr>
<tr><td>UCM_EVENT_MREMAP</td><td>mremap() is called</td></tr>
<tr><td>UCM_EVENT_SHMAT</td><td>shmat() is called</td></tr>
<tr><td>UCM_EVENT_SHMDT</td><td>shmdt() is called</td></tr>
<tr><td>UCM_EVENT_SBRK</td><td>sbrk() is called</td></tr>
<tr><td>UCM_EVENT_VM_MAPPED</td><td>memory is mapped to the process</td></tr>
<tr><td>UCM_EVENT_VM_UNMAPPED</td><td>memory is unmapped from the process</td></tr>
</table>

An event handler may modify the parameters, set the result, or do nothing and continue to the next handler.

### Installing the hooks

We use the following algorithm to install the memory hooks:

1. Install hooks for `mmap`/`munmap`/`mremap`/`shmat`/`shmdt`/`sbrk`
  1. libucm contains symbols with these names. If libucm is loaded before any other implementation of those functions (for example, by using LD_PRELOAD), nothing else should be done here. This is detected by calling the functions and checking if the events work.  
  1. If this didn't work, modify the relocation tables or all currently loaded objects (and objects that will be loaded in the future*) to point to our implementation of these functions.  
  1. TBD modify the loaded code of glibc to call our hooks (IBM's method)
  1. Test events again. If this failed, notify the user we can't install memory events.  

1. Install hooks for malloc/free/realloc/memalign
  1. Sometimes it's enough to have hooks for mmap/... to get those events when they are called from malloc/... as well. So first we do some memory allocations and check if we are able to get all events this way.
  1. If we can't, install legacy malloc hooks (`__malloc_hook`).  
    We have our own implementation of heap manager in libucm - ptmalloc3. After we replace the original heap manager, we keep track of which pointers were allocated by our library, so we would know ignore all others (since they were allocated by the previous heap manager). Also, we can't restore the previous state, so libucm.so is marked as 'nodelete'.
  1. If the former didn't work, modify the relocation tables to point to our implementation of malloc (and friends).
  1. If even that didn't work, notify the user we can't install memory events.
  1. If one of the methods was successful, modify the relocation tables to point to our versions of `malloc_trim`, `malloc_stats`, `mallinfo`, and so on.

### Thread safety

Memory events and API calls are thread safe.

### Configuration

libucm has a simple standalone configuration manager, with following settings:

<table>
<tr><td>name</td><td>default</td><td>meaning</td></tr>
<tr><td>UCX_MEM_LOG_LEVEL</td><td>WARN</td><td>Log level for memory events</td></tr>
<tr><td>UCX_MEM_ALLOC_ALIGN</td><td>16</td><td>Default malloc alignment</td></tr>
<tr><td>UCX_MEM_EVENTS</td><td>yes</td><td>Globally enable/disable memory events</td></tr>
<tr><td>UCX_MEM_MALLOC_HOOKS</td><td>yes</td><td>Enable/disable using the legacy malloc hooks</td></tr>
<tr><td>UCX_MEM_RELOC_HOOKS</td><td>yes</td><td>Enable/disable modifying relocation tables</td></tr>
</table>

### Logging

libucm has a standalone logger which support minimal set of formatting specifiers, and is malloc-safe.

### External references

* [Glibc malloc hooks](http://stackoverflow.com/questions/17803456/an-alternative-for-the-deprecated-malloc-hook-functionality-of-glibc)  
* [Valgrind malloc hooks](https://sourceware.org/git/?p=valgrind.git;a=blob;f=coregrind/m_replacemalloc/vg_replace_malloc.c;h=eb087676ca112f139c6c97e85d5a2fe50fbee34a;hb=HEAD)  

---
\* We also install relocation table hook for `dlopen()` to install all existing relocation patches to objects loaded in the future.
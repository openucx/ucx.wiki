UCX includes the libucm library, which provides methods to intercept events which map and unmap memory to/from the current process. These may be used by transports to optimize their handling of user-allocated memory, for example:
 - Maintain memory registration cache (and get notification when cached memory is unmapped)
 - Modify the way memory is allocated (e.g hugepages, MAP_PRIVATE vs MAP_SHARED)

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
